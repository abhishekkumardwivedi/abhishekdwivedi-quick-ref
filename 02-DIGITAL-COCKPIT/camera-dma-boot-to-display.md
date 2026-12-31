# Camera DMA from boot to display

[Home](../README.md) · [Back to Architecture](README.md) · [Memory Management](memory-management.md) · [Camera Pipeline](camera-pipeline.md)

## 1. The sequence at a glance

Follow one camera frame through two buffers. **A holds the captured image. B holds the GPU result.** The ISP can reuse A as soon as its last reader finishes, even while the display is scanning out B.

| When | What happens | What survives into the next frame |
|---|---|---|
| 1 · Boot | Linux discovers the SMMU and DMA masters from firmware. The SMMU driver registers the translation hardware. | Provider, MMIO resources and IRQ wiring |
| 2 · Device binding | Linux associates each master with its Stream IDs and isolation group. A translated domain supplies page tables. | Stream routing, translation context and device IRQ handlers |
| 3 · Stream setup | Gralloc allocates compatible input and output pools. Each importer maps the buffers it needs. | Backing pages and retained device mappings |
| 4 · Capture | The camera driver queues A and programs its DMA address. The ISP writes pixels and raises a completion interrupt. | A completed frame |
| 5 · Processing | CPU, GPU and NPU read A after capture completes. The GPU also writes B. | Separate completion records for each consumer |
| 6 · Presentation | The display waits for GPU output, then reads B. The camera can reclaim A independently. | Each slot returns to its own pool after its last user |
| 7 · Stop | Stop submissions, drain hardware, release mappings and drop references. | The device domains can remain attached |

> **Keep three questions separate.** Which device issued the transaction? Its Stream ID selects the translation context. Which pages does the address reach? The page tables answer that. When may another device overwrite those pages? The ownership and completion protocol decides.

This example uses Arm SMMUv2 and one Linux kernel. Addresses and IDs are illustrative. The snippets show API boundaries, with setup, error handling and vendor details abbreviated. Android Gralloc, a Linux V4L2 importer and a custom kernel importer are shown at their respective layers. A specific Qualcomm BSP may use AIS, KGSL or a different camera interface.

## 2. Boot and device binding

### One physical SMMU, two independent masters

The device tree describes each master's connection. These fragments omit unrelated resources. The SMMU node already exists and uses one ID cell.

```dts
&ife0 {
    iommus = <&apps_smmu 0x100>;
    interrupts = <GIC_SPI 200 IRQ_TYPE_LEVEL_HIGH>;
};

&gpu {
    iommus = <&apps_smmu 0x200>;
    interrupts = <GIC_SPI 210 IRQ_TYPE_LEVEL_HIGH>;
};
```

The shared phandle identifies the provider. Hardware or firmware determines the IDs emitted on the bus. The interrupt specifiers describe device events. Linux translates them into IRQ numbers, which can differ from the SPI numbers. The SMMU has separate fault interrupts.

Linux can discover the devices in either order. A master may defer probing until the provider is ready. The driver declares its DMA addressing capability through the DMA API.

```c
/* Inside the SMMU provider after hardware initialization */
ret = iommu_device_register(&smmu->iommu, &arm_smmu_ops, dev);

/* In the camera driver's probe, after allocating cam */
ret = dma_set_mask_and_coherent(dev, DMA_BIT_MASK(36)); /* example width */
if (ret)
    return ret;
irq = platform_get_irq(pdev, 0);
if (irq < 0)
    return irq;
return devm_request_irq(dev, irq, ife_irq, 0, "ife", cam);
```

The generic core maintains the provider registry in `iommu_device_list`. Start at the master's `struct device` when tracing a specific transaction.

```mermaid
flowchart TD
    I["ISP struct device"] -->|iommu| DI["struct dev_iommu for ISP"]
    G["GPU struct device"] -->|iommu| DG["struct dev_iommu for GPU"]
    DI -->|iommu_dev| P["Shared struct iommu_device"]
    DG -->|iommu_dev| P
    S["struct arm_smmu_device"] -->|embeds| P
    I -->|iommu_group| IG["Group 1"]
    G -->|iommu_group| GG["Group 2"]
    IG -->|domain| ID["ISP iommu_domain"]
    GG -->|domain| GD["GPU iommu_domain"]
    ID --> IC["CB1 and ISP page tables"]
    GD --> GC["CB2 and GPU page tables"]
```

The diagram assumes independently isolatable masters. A group is the minimum isolation unit. A domain describes an address space. Separate groups can share a compatible domain when deliberately attached that way.

| Kernel object or field | What to inspect |
|---|---|
| `dev->iommu->fwspec->ids[]` | Firmware stream identifiers |
| `dev->iommu->priv` | Arm driver master state, including `arm_smmu_master_cfg.smendx[]` |
| `arm_smmu_device.smrs[]` and `s2crs[]` | Stream matching and routing to a context bank on a matching SMMUv2 |
| `iommu_get_domain_for_dev(dev)` | Current device domain |
| `arm_smmu_domain.cfg.cbndx` and `.irptndx` | Context bank and fault IRQ indices |
| `arm_smmu_domain.pgtbl_ops` | Operations that install and remove translations |

For a stable domain, **adding a buffer normally changes page table entries while the context bank and its table root stay in place**. GPU context switches can change the selected address space.

## 3. Allocate once, map for each user

Gralloc chooses a compatible image layout and memory heap using the requested dimensions, format and usage. The returned handle can carry multiple FDs and metadata. This example assumes one DMA-BUF per image and a linear, importable layout.

```cpp
AHardwareBuffer_Desc a{};
a.width = 1920;
a.height = 1080;
a.layers = 1;
a.format = AHARDWAREBUFFER_FORMAT_Y8Cb8Cr8_420;
a.usage = AHARDWAREBUFFER_USAGE_CAMERA_WRITE |
          AHARDWAREBUFFER_USAGE_GPU_SAMPLED_IMAGE |
          AHARDWAREBUFFER_USAGE_CPU_READ_OFTEN;

AHardwareBuffer_Desc b = a;
b.format = AHARDWAREBUFFER_FORMAT_R8G8B8A8_UNORM;
b.usage = AHARDWAREBUFFER_USAGE_GPU_COLOR_OUTPUT |
          AHARDWAREBUFFER_USAGE_COMPOSER_OVERLAY;

AHardwareBuffer *A = nullptr, *B = nullptr;
if (AHardwareBuffer_allocate(&a, &A) != 0) return;
if (AHardwareBuffer_allocate(&b, &B) != 0) {
    AHardwareBuffer_release(A);
    return;
}
```

Check NPU import support separately. Flexible YUV does not guarantee NV12. A tensor requiring different dimensions or layout needs preprocessing. Android applications pass supported buffer handles. The raw FD examples below apply where the platform interface explicitly supplies a DMA-BUF FD.

### What each importer sees

| Consumer | Address for A | Address for B | Intended access |
|---|---|---|---|
| ISP | 0x80000000 | — | Write A |
| CPU process | 0x7F20000000 | — | Read A |
| GPU | 0xC0000000 | 0xC1000000 | Sample A, render B |
| NPU | 0x90000000 | — | Read A |
| DPU | — | 0x60000000 | Scan out B |

For a linear view with a common origin, ISP address `0x80001000` and GPU address `0xC0001000` reach the same byte at offset `0x1000` in A. Its physical page might be at `0xB5000000`. Adjacent virtual pages can map to scattered physical pages. Independent address spaces can also use identical numerical addresses.

### Inside a DMA-BUF importer

This is the success path for one attachment. Each call can fail with an error pointer. Unwind successful steps in reverse order. For V4L2 with VB2, let the framework perform this import once.

```c
struct dma_buf *buf = dma_buf_get(fd);
struct dma_buf_attachment *att = dma_buf_attach(buf, dev);
struct sg_table *sgt = dma_buf_map_attachment_unlocked(att, dir);

/* Only for hardware accepting one contiguous DMA segment */
if (sgt->nents == 1 && sg_dma_len(sgt->sgl) >= required_bytes)
    dma_addr = sg_dma_address(sgt->sgl);
/* Otherwise program a supported scatter list or reject this mapping. */
```

Use `DMA_FROM_DEVICE` for ISP writes, `DMA_TO_DEVICE` for device reads and `DMA_BIDIRECTIONAL` for a read/write attachment. The direction guides DMA and cache handling. It does not serialize access.

The DMA-IOMMU layer can reserve IOVA space through `struct iova_domain` and install translations for the backing pages. A GPU driver may separately allocate a GPU VA. Never assume the first DMA segment address is the shader-visible address.

### CPU access

A raw DMA-BUF exporter may support a persistent process mapping.

```cpp
void *p = mmap(nullptr, size, PROT_READ, MAP_SHARED, fd_A, 0);
if (p == MAP_FAILED) return;
```

The mapping belongs to the process's `mm_struct` and is described by a `vm_area_struct`. Threads in that process share it. Another process may map the same buffer at a different VA. Wait for capture completion before reading. For raw DMA-BUF access, bracket each CPU read with `DMA_BUF_IOCTL_SYNC` using START/READ and END/READ, handling errors and retries. The Android worker below uses Gralloc locking instead.

## 4. Capture one frame and complete the interrupt

Assume a configured single-planar V4L2 capture queue with DMA-BUF slots already requested. Queue the required pool before the first `VIDIOC_STREAMON`.

```cpp
v4l2_buffer q{};
q.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
q.memory = V4L2_MEMORY_DMABUF;
q.index = slot;
q.m.fd = fd_A;
if (ioctl(camera_fd, VIDIOC_QBUF, &q) < 0) return;
```

The camera driver takes a queued slot, records it as active and programs the ISP write master. The following excerpt assumes VB2 DMA-contiguous memory operations. Register names and completion bookkeeping are hardware-specific.

```c
dma_addr_t dst = vb2_dma_contig_plane_dma_addr(vb, 0);
writel(lower_32_bits(dst), cam->base + IFE_ADDR_LOW);
writel(upper_32_bits(dst), cam->base + IFE_ADDR_HIGH);
writel(1, cam->base + IFE_START);
```

The ISP emits SID 0x100 with the destination IOVA. CB1 translates it using the IOTLB or a page table walk. Once the device confirms the final writes have completed, the GIC delivers the ISP interrupt.

```c
static irqreturn_t ife_irq(int irq, void *data)
{
    struct camera_device *cam = data;
    u32 status = readl(cam->base + IFE_STATUS);
    if (!(status & IFE_WRITE_DONE))
        return IRQ_NONE;

    writel(IFE_WRITE_DONE, cam->base + IFE_CLEAR);
    struct vb2_buffer *vb = take_completed_slot(cam); /* driver helper */
    if (vb)
        vb2_buffer_done(vb, VB2_BUF_STATE_DONE);
    return IRQ_HANDLED;
}
```

The helper must match the hardware completion to the correct slot under suitable locking. A production driver handles error status and reports failed frames. An SMMU fault interrupt indicates a translation or permission problem and cannot certify frame completion.

```cpp
v4l2_buffer done{};
done.type = q.type;
done.memory = q.memory;
if (ioctl(camera_fd, VIDIOC_DQBUF, &done) < 0) return;
// Check V4L2_BUF_FLAG_ERROR before dispatching pool[done.index].
```

## 5. Run readers concurrently and control writes

```mermaid
flowchart TD
    A["A dequeued after ISP write"] --> CPU["CPU reads Y plane"]
    A --> GPU["GPU samples A and renders B"]
    A --> NPU["NPU reads input"]
    CPU -->|unlock| ALL["All A readers finished"]
    GPU -->|job complete| ALL
    NPU -->|inference complete| ALL
    ALL --> Q["Requeue A to ISP"]
    GPU -->|output ready| D["DPU scans out B"]
    D -->|display release| R["Return B to output pool"]
```

CPU threads submit accelerator work. A thread returning from submission proves only that the job was submitted. Each worker must report completion after its hardware has finished accessing the buffer.

**CPU worker** — The producer has already completed, so the acquire fence argument is -1. Use the actual plane stride.

```cpp
AHardwareBuffer_Planes planes{};
if (AHardwareBuffer_lockPlanes(A, AHARDWAREBUFFER_USAGE_CPU_READ_OFTEN,
                               -1, nullptr, &planes) == 0) {
    const auto& y = planes.planes[0];
    analyzeLuma(y.data, y.rowStride, y.pixelStride); // app helper
    AHardwareBuffer_unlock(A, nullptr);
}
```

**GPU worker** — Import the images and record a graphics pass sampling A into B. With a prepared command submission, layout transitions and an unsignalled fence, a blocking reference implementation can use the following calls.

```cpp
VkResult r = vkQueueSubmit(queue, 1, &submit, fence);
if (r == VK_SUCCESS)
    r = vkWaitForFences(device, 1, &fence, VK_TRUE, UINT64_MAX);
```

**Frame coordinator** — The following pseudocode spells out the completion contract. In a streaming implementation, use persistent queues and callbacks or release fences. Retain the frame references until all jobs finish.

```cpp
auto cpu = cpuPool.submit([A] { readAndUnlock(A); });
auto npu = npuPool.submit([A] { inferAndWait(A); });
auto gpu = gpuPool.submit([A, B] { renderAndWait(A, B); });

gpu.get();                       // GPU has finished reading A and writing B
displayUntilReleased(B);         // asynchronous, owns B until display release
cpu.get();
npu.get();
requeueCapture(A);               // all three readers have released A
```

These snippets show successful completion. On a timeout or device error, stop recycling the affected slot until the driver confirms cancellation or hardware quiescence.

### What if the GPU writes A instead?

| Situation | Required action |
|---|---|
| CPU, GPU and NPU all read A | Allow concurrent reads after producer completion and required cache synchronization. |
| GPU writes B while others read A | Allow it if B is free. Display must wait for the GPU. |
| GPU writes A through a read-only translation | Expect a permission fault if the translation enforces that permission. |
| GPU writes A through a writable translation while the NPU reads A | The access may succeed and corrupt the inference input. Wait for every other reader first. |
| GPU owns A exclusively | Use a writable, compatible image and an algorithm safe for in-place operation. Neighbourhood filters often need B. |

A fence orders work. Cache maintenance makes data visible. Page permissions constrain access. None of these alone implements the whole ownership protocol.

## 6. Stop and release

Stop new submissions, issue `VIDIOC_STREAMOFF` for capture, drain accelerator jobs and wait for display release. For each manually imported mapping, use the same attachment and direction used at map time.

```c
dma_buf_unmap_attachment_unlocked(att, sgt, dir);
dma_buf_detach(buf, att);
dma_buf_put(buf);
```

Release VB2-managed slots through the queue API. For the raw userspace path, call `munmap` and close owned FDs. For Android, release retained `AHardwareBuffer` references. A remaining consumer can keep the backing pages alive after the camera releases its mapping.

**Debugging shortcut** — If the first frame faults, inspect the faulting SID, IOVA, mapping extent and permissions. If corruption begins only when slots wrap around, trace each slot's last reader and next writer. If images show shifted rows, inspect plane offsets, stride and format.

## Source guide

- [Arm SMMU driver](https://codebrowser.dev/linux/linux/drivers/iommu/arm/arm-smmu/arm-smmu.c.html) and [IOMMU core](https://codebrowser.dev/linux/linux/drivers/iommu/iommu.c.html) cover provider registration, attachment and context programming.
- [Linux DMA-BUF](https://docs.kernel.org/driver-api/dma-buf.html) covers mapping, reservation locks, fences and CPU synchronization.
- [V4L2 DMA-BUF importing](https://docs.kernel.org/userspace-api/media/v4l/dmabuf.html) and [VB2](https://docs.kernel.org/driver-api/media/v4l2-videobuf2.html) cover queue ownership and completion.
- [Android hardware buffers](https://developer.android.com/ndk/reference/group/a-hardware-buffer) covers allocation and plane locking.
