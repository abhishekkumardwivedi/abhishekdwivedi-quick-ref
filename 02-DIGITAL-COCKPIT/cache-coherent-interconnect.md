# Cache coherency from CPU stores to camera DMA

[Digital Cockpit](README.md) · [Memory management](memory-management.md) · [Camera DMA from boot to display](camera-dma-boot-to-display.md)

**Can CPU1 read 120 while DDR still holds 100?** Yes. A write-back cache can hold the newest copy. A coherent read can obtain it from the owner without waiting for a DDR write-back.

## 1. Where the hardware sits

```mermaid
flowchart TD
    A["CPU0 · MMU and caches"] <--> H
    B["CPU1 · MMU and caches"] <--> H
    D["DMA master · IOVA"] --> S["SMMU · translation and permissions"]
    S -->|"I/O coherent request"| H
    subgraph N["System interconnect"]
      H["Home node · coordinates ownership"] <--> F["Directory or snoop filter"]
      H <--> M["Memory path · optional system cache"]
    end
    S -->|"Non-snooping request"| M
    M <--> C["DDR controller"] <--> R["DDR"]
```

This is a logical view. Coherency logic can reside in a dedicated interconnect or be distributed across clusters and the NoC. A cluster can resolve a local transfer without involving the system fabric.

- **Translation** lets a CPU virtual address and a device IOVA reach the same physical bytes. An SMMU mapping alone says nothing about snooping.
- **Coherency** coordinates access to a physical cache line within a sharing domain. A directory or snoop filter narrows the search for cached copies. A snoop asks a participant to report state, supply data or invalidate a copy.
- **Ordering and completion** tell consumers when they may use the data. A coherent cache line provides no guarantee that a whole frame is ready.

## 2. Follow one line through two cores

Assume a 64-byte line and ordinary shareable, cacheable memory. A four-byte value at physical address `0x90001008` belongs to line `0x90001000–0x9000103F`. The same rules apply to stack, heap and global data. A local held entirely in a register has no cache line. Two independent counters on one line can repeatedly transfer write ownership between cores. This is **false sharing**.

The table uses MOESI as an example with synchronized accesses. It shows one legal sequence, with no intervening eviction until the last row.

| Event | CPU0 | CPU1 | DDR |
|---|---|---|---|
| Both have read the value | Shared 100 | Shared 100 | 100 |
| CPU0 obtains write ownership and stores 120 | Modified 120 | Invalid | 100 |
| CPU1 reads after the store | Owned 120 | Shared 120 | 100 |
| CPU1 obtains write ownership and stores 150 | Invalid | Modified 150 | 100 |
| Dirty line eventually reaches DDR after eviction through all levels | Invalid | Invalid | 150 |

**On a write**, the writer invalidates other copies as needed to gain ownership. It retains the new data. Further stores while it holds exclusive write permission can stay local.

**On a read miss**, the fabric resolves who can supply the current data. In the third row CPU0 remains responsible for the dirty line while CPU1 has a readable copy. The protocol can route data through a home node or allow direct forwarding. Arm CHI calls the latter Direct Cache Transfer (DCT).

```mermaid
sequenceDiagram
    participant B as CPU1
    participant H as Home node
    participant A as CPU0
    B->>H: Request shared line
    H->>A: Snoop and request forwarding
    A-->>B: Supply line containing 120
    A-->>H: Report snoop result
    Note over B,A: DDR can still hold 100
```

Control messages are simplified. A shared cache can also supply a current line. DDR can serve the read when its copy is current. **Invalidation** makes a cached copy unusable. **Cleaning** propagates dirty data to a required point in the hierarchy, which may be short of DDR.

## 3. Apply it to an ISP frame buffer

Suppose a CPU previously read frame 100 and an ISP reuses that buffer for frame 101. First wait for all previous readers to release it. Then consider how the ISP reaches memory.

| Access path | What happens when the ISP writes? | Driver responsibility |
|---|---|---|
| I/O coherent | Hardware resolves conflicts with participating CPU caches. | Wait for capture completion and obey the mapping API. Check accelerator-private cache rules separately. |
| Non-snooping | A CPU may retain lines from frame 100. | Use the DMA API at ownership transitions so the platform performs required cache maintenance. |

For a **reused streaming mapping** created with `DMA_FROM_DEVICE`, assume the CPU has finished reading the previous frame. The capture and wait functions below represent driver-specific operations.

```c
dma_sync_single_for_device(dev, dma, size, DMA_FROM_DEVICE);
start_capture(dma);
wait_for_completion(&frame_done);  /* signalled after final DMA write */
dma_sync_single_for_cpu(dev, dma, size, DMA_FROM_DEVICE);
inspect_frame(cpu_addr);           /* read only */
```

The first mapping already hands ownership to the device. The example shows reuse. For `dma_alloc_coherent()`, explicit streaming cache sync calls are unnecessary. Descriptor ordering and completion still matter.

For a shared **DMA-BUF**, wait for the producer fence and bracket kernel CPU access with `dma_buf_begin_cpu_access()` and `dma_buf_end_cpu_access()`. Userspace uses `DMA_BUF_IOCTL_SYNC` around mapped CPU access. These operations handle cache visibility. The queue or fence protocol must also exclude conflicting writes. If the GPU needs to modify a frame while the DPU scans it out, use a separate output buffer or wait for display release.

## 4. What to verify on SA8295P or Ride Flex

Check each master and port in the platform documentation and BSP. Verify the snoop capability, transaction attributes, firmware or device-tree coherency declaration and driver mapping API. A shared SMMU or system cache alone cannot establish that an ISP, GPU and DPU all snoop CPU caches. The MOESI states and CHI forwarding path above illustrate possible implementations. The exact Qualcomm topology and protocol remain unverified.

## Further reading

- [Arm AMBA CHI introduction, including direct cache transfer](https://documentation-service.arm.com/static/63299d8f2541e15bcc229c49)
- [Linux DMA mapping guide](https://docs.kernel.org/core-api/dma-api-howto.html)
- [Linux DMA-BUF synchronization](https://docs.kernel.org/driver-api/dma-buf.html)
