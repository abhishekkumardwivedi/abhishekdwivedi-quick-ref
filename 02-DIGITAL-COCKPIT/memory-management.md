# Memory Management, DMA, IOMMU and Cache Coherency

[Home](../README.md) · [Back to Architecture](README.md) · [CV](../CV-Abhishek-Dwivedi.md)

**Follow one frame from camera capture to display.** The ISP writes pixels, the DPU reads them, and a CPU may inspect them. Each needs a valid mapping and a defined time to access the buffer.

[Camera DMA from boot to display](camera-dma-boot-to-display.md) follows two buffers through driver setup, capture interrupts, concurrent reads and display release.

> Representative Arm64 Linux architecture. The routes, addresses and grouping of translation units below are illustrative. Confirm actual stream IDs, coherency, clocks and power dependencies against the target BSP and SoC documentation.

## Physical and Virtual Address Spaces

**Where does the IOMMU sit?** Follow a DMA request from its source. A translated stream encounters an IOMMU on its route to the target. Some NoC segments can precede translation. The DDR controller can receive requests from many sources that have already translated their addresses.

```mermaid
flowchart TB
 subgraph SW["Software configuration"]
  VM["Linux MM and scheduler"]
  DR["Camera and display drivers"]
  IO["DMA API and IOMMU domains"]
  DR --> IO
 end
 subgraph HW["Hardware request paths"]
  CPU["CPU cores and local MMUs"]
  CAM["ISP write master"]
  DISP["DPU read master"]
  ACC["GPU or NPU master"]
  A["Camera TBU"]
  B["Display TBU"]
  C["Compute TBU"]
  CPU --> Cache["CPU caches"]
  CAM -->|IOVA and SID| A
  DISP -->|IOVA and SID| B
  ACC -->|IOVA and SID| C
  Cache <--> CF["Coherent interconnect"]
  C -->|Coherent example| CF
  A -->|PA| N["Memory NoC and QoS"]
  B -->|PA| N
  CF <--> N
  N <--> L["Optional system cache"]
  L <--> M["DDR controller and PHY"]
  M <--> RAM["External LPDDR"]
 end
 VM -.-> CPU
 IO -.-> T["SMMU translation control unit"]
 T -.-> A
 T -.-> B
 T -.-> C
 T -->|Table reads| N
 classDef sw fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef tr fill:#f3e8ff,stroke:#9333ea,color:#581c87
 classDef mem fill:#dcfce7,stroke:#15803d,color:#14532d
 class VM,DR,IO sw
 class A,B,C,T tr
 class CF,N,L,M,RAM mem
```

Solid arrows show memory requests or exchanges. Dotted arrows show configuration or translation support. Read data returns to the requester. A cache can satisfy a request before it reaches DDR.

### One buffer, three views

Example with 4 KiB pages, separate device domains and a CPU mapping. Each column shows page bases.

| CPU VA | ISP IOVA | DPU IOVA | System PA |
|---|---|---|---|
| `0x7F001000` | `0x40001000` | `0x60001000` | `0x98001000` |
| `0x7F002000` | `0x40002000` | `0x60002000` | `0xA5007000` |
| `0x7F003000` | `0x40003000` | `0x60003000` | `0xBC009000` |

Trace byte offset `0x1040` from the buffer start. ISP write address `0x40002040` and DPU read address `0x60002040` both resolve to `0xA5007040`. The page offset survives translation. Contiguous IOVA space can hide scattered physical pages when the mapping supports it.

## Page Tables, MMU and IOMMU

### Per-core translation

```mermaid
flowchart TB
 P["Process address space · mm_struct"] --> R["Page table root in memory"]
 R -.->|Root address| A["Core 0 · TTBR and ASID"]
 R -.->|Root address| B["Core 1 · TTBR and ASID"]
 A --> X["Core 0 · instruction and data TLBs"]
 B --> Y["Core 1 · instruction and data TLBs"]
 X -->|Miss| W["Core 0 table walker"]
 Y -->|Miss| V["Core 1 table walker"]
 W -->|Descriptor reads| R
 V -->|Descriptor reads| R
 X -->|Hit and permitted| C["Core 0 cache access"]
 Y -->|Hit and permitted| D["Core 1 cache access"]
 C <--> F["Coherent fabric"]
 D <--> F
```

Two threads can run on separate cores with the same page tables. Each core uses its active translation context. Linux normally uses TTBR0_EL1 for user mappings and TTBR1_EL1 for kernel mappings. ASIDs distinguish cached translations across address spaces. A context switch can retain valid tagged entries.

A TLB miss triggers a lookup. A valid walk refills the translation cache. A missing or forbidden mapping can raise a synchronous abort. Linux may resolve a demand fault or signal the process. When removing a mapping, the kernel invalidates stale translations on relevant CPUs before unsafe reuse. Data cache coherency alone cannot do this.

### DMA translation and hardware interfaces

```mermaid
flowchart TB
 I["ISP master"] -->|IOVA and SID| A["TBU A · IOTLB"]
 D["DPU master"] -->|IOVA and SID| B["TBU B · IOTLB"]
 A -->|Translated write| F["Memory fabric"]
 B -->|Translated read| F
 A <-.->|DTI| T["TCU · stream lookup and table walker"]
 B <-.->|DTI| T
 T -->|Descriptor fetch| F
 F --> R["Tables and frame pages"]
 K["Arm SMMU driver"] -->|MMIO and command queue| T
 T -->|Fault event and IRQ| G["GIC"]
 G --> K
```

A translation buffer unit (TBU) can forward a permitted hit locally. On a miss the translation control unit (TCU) can supply the mapping over DTI. Frame data stays on the master data path. Multiple streams can share a TBU.

| Interface | What crosses it |
|---|---|
| AXI AR and R | Read address and attributes, returning data and status |
| AXI AW, W and B | Write address, payload and response |
| Stream metadata | Stream ID selects stream configuration. Optional SSID selects a substream. AXI transaction IDs serve ordering and response matching |
| DTI | Translation requests, replies and invalidations |
| CPU control | MMIO configuration and memory-backed queues on SMMUv3 |
| Fault reporting | SMMUv3 event records and interrupt notification |
| Platform control | Clocks, reset, power and isolation handshakes |

SMMUv3 uses stream table entries and, for stage 1, context descriptors. SMMUv2 uses stream mapping and context banks. Device tree `iommus` describes the platform association. The hardware or fabric supplies the SID. Mapping a new frame allocates no new SID.

## Kernel and User-space Allocation

```mermaid
flowchart TD
 H["DMA heap or graphics allocator"] --> P["Backing pages"]
 P --> B["Shared DMA-BUF object"]
 B -->|Optional mmap| V["VMA in process mm_struct"]
 V --> C["CPU page tables · VA to PA"]
 B --> A["Attach to ISP device"]
 B --> D["Attach to DPU device"]
 A --> M["Map attachment for device writes"]
 D --> N["Map attachment for device reads"]
 M --> I["ISP domain · IOVA to PA"]
 N --> J["DPU domain · IOVA to PA"]
 I --> X["ISP DMA registers or descriptors"]
 J --> Y["Display plane addresses"]
```

Linux MM manages address spaces. A normal user process receives an `mm_struct` describing its mappings. A VMA records a range and its policy. Page table entries can be installed later on demand. A device-only buffer can exist without a user VA.

For translated DMA, the mapping layer typically reserves IOVA space in the device domain and installs translations to backing pages. Drivers consume the returned DMA addresses and segment lengths. Direct DMA may use bus addresses without allocating IOVAs.

## Reserved Memory, CMA and DMA Buffers

| Choice | When it helps | Constraint |
|---|---|---|
| Reserved region | Firmware or fixed platform ownership | Check permissions, reuse policy and CPU mapping rules |
| CMA | A device needs physical contiguity | Allocation can stall or fail under pressure |
| Scatter-gather pages | Device supports multiple segments or suitable IOMMU mapping | Validate segment count, alignment, boundaries and DMA mask |
| Coherent allocation | Descriptor rings or shared control blocks | Ordering barriers can still be required |

For an imported DMA-BUF, use `dma_buf_attach()` and `dma_buf_map_attachment()`. The returned scatter-gather table is already mapped for that device. Consume `sg_dma_address()` and `sg_dma_len()` for each mapped segment. Check errors and reject unsupported layouts. After hardware stops accessing the buffer, unmap the attachment, detach and release the reference. Keep mappings alive across frames when the pool and driver allow it.

## Cache Coherency and Synchronization

[Cache coherency from CPU stores to camera DMA](cache-coherent-interconnect.md) traces how CPU1 can read 120 while DDR still holds 100, then applies the same reasoning to ISP buffer reuse.

```mermaid
flowchart TB
 A["CPU dirty cache line"] <-->|Snoop and response| H["Coherent home node and directory"]
 B["I/O coherent DMA after translation"] --> H
 H <--> F["Memory fabric"]
 C["Non-snooping DMA after translation"] --> F
 F <--> M["System cache or DDR"]
```

A coherent read can obtain the latest line from a CPU cache. A non-snooping master may see older contents unless software performs the required ownership transitions.

| Question | Mechanism |
|---|---|
| Which bytes may this device access? | SMMU mapping and permissions |
| Are writes visible to the next owner? | Hardware coherency or DMA cache synchronization |
| Are descriptors visible before ownership changes? | Appropriate DMA barriers and ordered MMIO |
| Has the producer completed? | Completion event or fence |

For a reused streaming mapping, use the matching `dma_sync_*_for_cpu()` and `dma_sync_*_for_device()` APIs as required. For kernel CPU access to DMA-BUF, bracket access with `dma_buf_begin_cpu_access()` and `dma_buf_end_cpu_access()`. Wait for conflicting work separately.

## Shared Memory and Zero-copy

```mermaid
sequenceDiagram
 participant Q as Buffer pool
 participant I as ISP
 participant D as DPU
 Q->>I: Queue free buffer with ISP mapping
 I->>I: Write frame
 I-->>Q: Capture completion
 Q->>D: Present after producer completion using DPU mapping
 D->>D: Scan out pixels
 D-->>Q: Release after last display read
 Q->>I: Requeue for capture
```

The same pages can serve both devices if format, stride, modifier and access policy agree. Capture completion permits display consumption. Only the last consumer's release permits overwrite. A GPU conversion may require a second output buffer.

## Android Memory Pressure and Graphics Buffers

Track unique backing allocations across gralloc handles, BufferQueue slots and DMA-BUF imports. A duplicated file descriptor can reference the same allocation. Check outstanding fences and retained buffers when memory grows after repeated camera open and close cycles. Process RSS alone can miss device allocations or double-count shared pages.

## Hypervisor Partitioning and Isolation

```mermaid
flowchart TB
 A["Android guest VA"] --> B["CPU stage 1 · guest page tables"]
 B -->|IPA| C["CPU stage 2 · hypervisor"]
 D["Assigned device IOVA"] --> E["SMMU stage 1 if enabled"]
 E -->|IPA| F["SMMU stage 2 · host policy"]
 C --> G["Permitted system physical pages"]
 F --> G
 H["QNX host or hypervisor"] -.-> C
 H -.-> F
```

This nested example uses an intermediate physical address (IPA). CPU stage 2 controls guest CPU accesses. Assigned DMA streams require their own protection. With a host camera backend, trace the host device mapping and the shared pages exported to Android. Check who owns the physical stream before interpreting guest addresses.

## Profiling, Leaks and Bandwidth

For 1920 × 1080 NV12 at 30 fps, one tightly packed frame occupies 3,110,400 bytes. Capture writes plus one display read per frame require about **186.6 MB/s** of pixel traffic. Scanout at 60 reads per second raises that estimate to **279.9 MB/s**. Allow for stride, compression, cache hits and additional consumers when comparing with DDR counters.

### Fault monitoring and power

```mermaid
flowchart TD
 A["CPU abort"] --> E["Kernel exception handler"]
 B["SMMU event · SID and IOVA"] --> G["GIC and fault handler"]
 C["NoC timeout or DDR ECC if available"] --> R["Platform error handler"]
 D["Missing frame completion"] --> T["Driver deadline monitor"]
 G --> H["Health manager and recovery policy"]
 R --> H
 T --> H
 H --> L["Quiesce and recover affected device"]
 H -.->|Qualified progress| W["SoC watchdog service"]
 H -.->|Heartbeat| S["Independent safety MCU"]
 S --> P["External PMIC watchdog service"]
 PM["Runtime PM and platform firmware"] --> K["Clocks, resets and power domains"]
 K -.-> U["ISP, translation units and fabric"]
```

A watchdog detects lost progress through missed servicing. It cannot identify the failing IOVA. Capture diagnostics before reset where possible.

| Symptom | First evidence to collect |
|---|---|
| ISP write fault | SID, fault address, direction, plane bounds and mapping lifetime |
| Stale pixels without faults | Producer and release fences, cache ownership, stride |
| Timeout after resume | Clock and power state, domain restoration, NoC votes, IRQ delivery |
| Increasing buffer count | Unreturned slots, pending fences, attachment and reference lifetimes |

**Suspend** — Block submissions, stop DMA, drain transactions and resolve pending work. Release mappings only when safe. Quiesce affected translation interfaces before removing required bandwidth, clocks or power. Preserve shared resources for active masters. DDR self-refresh depends on system-wide policy.

**Resume** — Restore dependencies and translation state before enabling DMA. Verify the first frame completion and display release.

### Linux source entry points

| Topic | Paths to inspect in the target tree |
|---|---|
| Address spaces and faults | `include/linux/mm_types.h`, `mm/memory.c`, `arch/arm64/mm/context.c` |
| DMA and sharing | `kernel/dma/`, `drivers/dma-buf/` |
| Translation | `drivers/iommu/dma-iommu.c`, `drivers/iommu/iova.c`, `drivers/iommu/arm/` |
| Fabric and power | `drivers/interconnect/qcom/`, `drivers/base/power/runtime.c`, `drivers/watchdog/qcom-wdt.c` |

## Interview Questions and Quick Revision

- **Can two cores use the same VA concurrently?** Yes. The active address spaces determine whether the backing pages match.
- **Can the display reuse the camera IOVA?** Only if its own mapping makes that address valid for the intended pages. Use its returned DMA address.
- **Why can a valid translation still produce a torn frame?** The producer may overwrite pages before scanout finishes.
- **Why can a camera hang without an SMMU fault?** A valid request can stall downstream, or a completion interrupt may never reach the driver.

## References

- [Arm AMBA 5 and Distributed Translation Interface](https://www.arm.com/architecture/system-architectures/amba/amba-5)
- [Linux page tables](https://docs.kernel.org/mm/page_tables.html)
- [Linux DMA mapping guide](https://docs.kernel.org/core-api/dma-api-howto.html)
- [Linux DMA-BUF sharing and synchronization](https://docs.kernel.org/driver-api/dma-buf.html)
- [Linux runtime power management](https://docs.kernel.org/power/runtime_pm.html)
