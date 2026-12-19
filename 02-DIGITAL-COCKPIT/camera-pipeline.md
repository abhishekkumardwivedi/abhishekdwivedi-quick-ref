# Camera Pipeline

[Home](../README.md) · [Back to Architecture](README.md) · [CV](../CV-Abhishek-Dwivedi.md)

> Architect-level reference. Platform-specific configuration must be verified against the target BSP and safety concept.

<!-- CAMERA-E2E-START -->
## End-to-End Automotive Camera Pipeline (GMSL2, CSI-2, DTS, V4L2, AIS/QCarCam, Display)

```mermaid
flowchart TD
 S[CMOS sensor / optional ISP] --> SER[GMSL2 serializer]
 SER -->|Coax / PoC| DES[Quad deserializer]
 DES -->|CSI-2 / VC 0–3| PHY[D-PHY or C-PHY]
 PHY --> CSID[CSI decoder]
 CSID --> IFE[IFE / ISP or RDI]
 IFE -->|DMA / SMMU| BUF[Frame buffer pool]
 BUF --> AIS[AIS / QCarCam]
 AIS --> GPU[GPU dewarp / stitch]
 AIS --> NPU[NPU perception]
 AIS --> COMP[Compositor / protected overlay]
 GPU --> COMP
 COMP --> DPU[DPU / scanout]
 DPU --> PANEL[DSI / DP / eDP panel]
 VIP[VIP / safety MCU] -.->|I2C / GPIO / FSYNC / health| DES
```

### 1. Terminology & Safety Framing
- **CSI-2:** Camera Serial Interface 2 packet protocol. Informal “CSI 5” notes may refer to C-PHY; verify the actual interface. C-PHY uses three-wire trios with embedded clock; D-PHY uses differential data lanes and typically a separate clock lane.
- **SLA/SLB:** Project-specific safety partition labels; map them to ASIL-A/ASIL-B only if the safety architecture explicitly allocates those integrity levels. Rear/surround-view visibility and telltale requirements may be ASIL-B depending on HARA. Freedom from interference (FFI) covers memory, timing, communication and shared resources.

### 2. External to SoC — Sensor → Harness → Deserializer
- **CMOS sensor:** Captures RAW10/RAW12 or, with ISP processing, YUV422; optional embedded metadata carries frame counter, exposure and temperature. ISP and serializer may be separate or integrated.
- **GMSL2 (Gigabit Multimedia Serial Link 2):** Serializer transports video with link integrity mechanisms over coax, typically 3 or 6 Gbps forward link, with optional PoC (Power over Coax). Bidirectional control supports I2C/GPIO tunneling; exact CRC coverage is device/configuration dependent.
- **Control plane:** VIP/safety MCU (e.g. RH850) may own I2C/I3C where supported, rails, reset/PWDN, FSYNC and link-lock/fault interrupts. Independent monitoring reduces dependence on the SoC OS; verify actual bus ownership and fault reaction.
- **Quad deserializer:** Terminates up to four links, monitors link integrity and can aggregate streams onto CSI-2 using VC 0–3, subject to output bandwidth and routing configuration.

### 3. SoC Hardware — Ingress → Capture → Memory
- **CSIPHY:** Physical reception, lane/trio configuration, deskew and high-speed/low-power transitions as supported.
- **CSID (CSI Decoder):** Parses packet headers, checks header ECC and payload CRC, routes virtual channels/data types; embedded metadata may be captured separately rather than discarded.
- **IFE (Image Front End):** ISP processing (demosaic, statistics, crop/scale as supported); AWB/AEC algorithms may run in software and program hardware/sensor controls. RDI (Raw Dump Interface) provides a bypass capture path where supported.
- **DMA:** Writes frames into queued buffers, commonly triple/quad buffering; frame-done IRQ and timestamps drive completion. GPU/NPU/display may import compatible buffers without copying.
- **SMMU (System Memory Management Unit)/IOMMU:** Translates device IOVA to physical memory (potentially through IPA in a two-stage configuration). Stream IDs select translation contexts. Hypervisor/host/firmware ownership varies; isolation supports but does not alone prove FFI.

### 4. Build-Time Configuration — DTS/DTB & AIS
- **DTS (Device Tree Source) / DTB (Device Tree Blob):** Describe hardware resources, endpoint graph, CSI lane/trio wiring, clocks, interrupts, regulators, IOMMU specifiers and reserved-memory/no-map regions where required. VC routing may be configured in drivers or AIS topology rather than static endpoints.
- **Carve-outs:** Reserve only when required by platform/security/safety design; ordinary capture buffers are commonly allocated dynamically. Fallback image storage is a separate safety-design decision.
- **AIS XML/topology:** Logical camera input → physical CSI port/VC/data type → capture path → format/buffer policy. Exact schema and I2C ownership depend on BSP.

### 5. Kernel & Runtime — Linux / QNX
- **Probe:** Register sensor/bridge, CSIPHY, CSID and IFE resources; bind media graph and configure IOMMU domains. Trusted platform configuration establishes Stream ID ownership.
- **Linux V4L2 (Video4Linux2):** Capture nodes and subdevices expose supported streams; node numbers are dynamic and not necessarily equal to VC IDs.
- **Typical ioctl sequence:** VIDIOC_S_FMT → VIDIOC_REQBUFS → VIDIOC_QBUF → VIDIOC_STREAMON → VIDIOC_DQBUF → process/requeue → VIDIOC_STREAMOFF. DMABUF import or MMAP depends on driver support.
- **QNX:** Qualcomm AIS resource manager/camera driver framework rather than assuming Linux V4L2 ABI.

### 6. User Space — AIS / QCarCam
- **AIS (Automotive Imaging System):** Privileged camera service manages capture resources, buffer pools, sharing and lifecycle; Linux dma-buf, Android AHardwareBuffer and QNX Screen buffers are platform-specific integration mechanisms, not interchangeable handles.
- **QCarCam:** C/C++ client interface for input discovery, open, configure buffers, start, acquire/release frames, callbacks, stop and close. API spellings vary; conceptual names include QCarCamOpen, QCarCamSetBuffers, QCarCamStart and QCarCamGetFrame. Check installed headers (often qcarcam_* names).
- **Client:** OEM/Tier-1 reverse-gear logic, guidelines, GPU fisheye dewarp/stitching and NPU perception submission.
- **Health:** Monitor frame sequence/timestamp progression, link/CSI errors, buffer starvation and watchdog deadlines. Detect stalled frames independently of display VSYNC. Use a safety-approved unavailable/stale indication or explicitly marked fallback image; never silently present an old frame as live.

### 7. Output — Compositor → DPU → Panel
- **Fence-driven handoff:** Capture completion, GPU/NPU work and display scanout synchronize via platform-specific fences (Linux dma_fence/sync_file or equivalent). Release buffer only after all consumers finish.
- **Compositor:** QNX Screen, DRM/KMS (Direct Rendering Manager/Kernel Mode Setting) or Android SurfaceFlinger/HWC depending on display ownership.
- **DPU (Display Processing Unit):** Hardware planes, scaling, blending, Z-order and scanout. Safety overlay ownership and protection require trusted configuration and verification.
- **Physical output:** MIPI DSI (Display Serial Interface), DP (DisplayPort) or eDP (embedded DisplayPort); panel bridge/serializer may be present.

<!-- CAMERA-E2E-END -->

## Sensor, Lens, Serializer and Deserializer

- Lens/FOV, distortion, sensor resolution, HDR, exposure and rolling/global shutter determine image quality and latency.
- RAW Bayer needs ISP processing; YUV sensors can bypass much of the SoC ISP. Configure serializer/deserializer link mode, CSI data type, VC and frame synchronization consistently.
- Bring-up order: rails/reset → control bus → link lock → sensor ID → mode/FSYNC → CSI output → frame validation.

## MIPI CSI-2, CSI-PHY and CSI Decoder

- CSI-2 long packets carry payload and CRC; header ECC protects header fields. Frame start/end short packets delimit frames. VC and data type identify streams.
- D-PHY lane rate and C-PHY trio symbol rate are not directly interchangeable. Size aggregate throughput with protocol overhead and sensor timing margin.
- Debug PHY lock/settle timing, lane polarity/mapping, ECC/CRC, VC/data type mismatch and frame counters.

## ISP Front End and Image Processing

- Typical RAW path: black-level correction → defect correction → demosaic → color correction → tone mapping → YUV output (ordering varies).
- AEC/AWB/AF use statistics and control loops; RDI captures selected data without full ISP processing. YUV cameras often use RDI or a suitable bypass path.
- IFE, IPE and other accelerator availability depends on Qualcomm SoC/BSP.

## Device Tree, Driver and Sensor Configuration

- DTS describes hardware; driver and topology configure runtime routes and DMA. Example below is schematic, not a Qualcomm binding.

```dts
/* Illustrative only: use actual BSP bindings and phandles. */
camera@1a {
    reg = <0x1a>;
    port {
        sensor_out: endpoint {
            remote-endpoint = <&csi_in>;
            data-lanes = <1 2 3 4>;
        };
    };
};
/* Capture device may reference iommus = <&smmu STREAM_ID>;
 * and memory-region = <&camera_reserved> when required. */
```
- Driver probe obtains clocks/regulators/IRQ, attaches IOMMU as configured, registers subdevices and validates formats. Runtime starts upstream/downstream blocks in BSP-defined order; unwind on failure.

## DMA, Stream IDs, IOMMU and Buffers

- Stream ID identifies DMA transaction context, not a buffer. IOVA is programmed into DMA hardware; PA is managed by the mapping layer. CPU virtual address is separate.
- Allocate/import buffers → attach/map for device → obtain DMA address → program descriptors → completion IRQ → synchronize consumers → unmap/release.
- Linux illustrative kernel flow: dma_alloc_coherent() for suitable coherent allocations or dma_buf_attach()/dma_buf_map_attachment() for shared buffers; use DMA API, not virt_to_phys() as a substitute. Respect scatter-gather support, cache coherency and mapping lifetime.
- Reserved-memory/no-map is not itself a security firewall. Verify SMMU and interconnect access policy. Never reuse a buffer while capture, GPU or display owns it.

## V4L2, Media Controller and Platform APIs

- Enumerate media topology and capabilities with media-ctl/v4l2-ctl on supported Linux BSPs. Configure subdevice formats/routes and capture format consistently.
- MMAP: request buffers, query/map, queue, stream, dequeue/requeue. DMABUF: import external FDs when supported. Multi-planar formats require per-plane descriptors.
- Check bytesused, sequence, timestamp, error flags and ioctl return codes. Stop streaming before releasing resources.

## Qualcomm AIS: Platform-specific Integration to Verify

- AIS abstracts camera hardware for clients; QCarCam logical input IDs are not necessarily Linux device nodes or CSI VCs.
- Typical lifecycle: initialize → query inputs → open → set parameters/buffers → register callbacks → start → get frame → release frame → stop → close → uninitialize.
- On SA6145/SA8155-class platforms confirm AIS version, OS, XML schema, camera driver ownership, buffer import/export and callback semantics from authorized BSP headers/docs. Do not assume AIS uses V4L2 internally on every Linux build or on QNX.
- Multi-client policy must define ownership, buffer lifetime, backpressure and restart behavior.

## Android Camera HAL and Native Services

- Standard Android path: app/Camera2 → CameraService → camera provider/HAL (AIDL or HIDL depending on release) → vendor driver/framework.
- Automotive AIS or EVS (Extended View System) may provide a separate low-latency path; integration with Camera HAL is OEM-specific.
- Gralloc/AHardwareBuffer handles, usage flags, format/modifier and fences must be compatible with producer/consumer. Protect privileged camera access via permissions and SELinux.

## Image Formats, Stride and Frame Timing

| Format | Nominal bits/pixel |
|---|---:|
| RAW10 packed | 10 |
| RAW12 packed | 12 |
| YUV422 packed | 16 |
| NV12 (YUV420) | 12 |
| RGBA8888 | 32 |

- Stride may exceed width × bytes/pixel; plane alignment, padding and compression affect allocation. RAW10 may be unpacked to 16-bit containers.
- Distinguish sensor exposure start, frame start/end, DMA completion and presentation timestamps. Synchronize clock domains before comparing.

## Latency, Throughput and Synchronization

- Four 1920×1080 YUV422 cameras at 30 fps: 4 × 1920 × 1080 × 2 × 30 = 497.7 MB/s payload (~3.98 Gbps), excluding overhead. Three packed buffers per camera require ~49.8 MB before alignment.
- DDR traffic includes capture writes plus GPU/NPU reads, processing writes and scanout reads; budget each pass.
- End-to-end latency = exposure/readout + transport + capture + queue + compute + composition + scanout/panel. At 30 fps a frame period is 33.3 ms; excess queue depth adds latency.
- FSYNC aligns sensor acquisition; fences align buffer ownership, not exposure. Measure glass-to-glass latency with synchronized stimulus/display instrumentation.

## Fault Detection, Debugging and Interview Questions

| Symptom | Check |
|---|---|
| No frames | Rails/reset, I2C, link lock, CSI route, stream state |
| CRC/ECC errors | Cable, signal integrity, PHY timing, lane config |
| Wrong camera | VC/data type and logical input mapping |
| SMMU fault | Stream ID/domain, IOVA mapping, permissions, lifetime |
| Corrupted image | Format, stride, plane offsets, cache synchronization |
| Frozen image | Sensor counter, DMA IRQ, queue starvation, fences, compositor |
| High latency | Exposure, queue depth, copies, scheduling, VSYNC |

- Safety verification: inject link loss, stalled sensor, buffer starvation and guest restart in authorized lab; check detection/reaction time, stale indication and recovery against allocated requirements.
- Interview: explain DTS vs runtime DMA allocation; VC vs Stream ID; RDI vs ISP; zero-copy vs isolation; AIS vs V4L2; capture completion vs release fence.

## Quick Revision

- Sensor → serializer → coax → deserializer → CSI PHY → CSID → IFE/RDI → DMA/SMMU → AIS/QCarCam → compute/compositor → DPU → panel.
- VC identifies CSI stream; Stream ID identifies DMA context; IOVA identifies mapped device address.
- DTS describes topology; driver configures hardware; AIS manages logical camera sessions; client owns business logic.
- Zero-copy requires compatible formats, memory domains, ownership and synchronization. FFI requires evidence beyond memory protection.


## References

- [MIPI CSI-2](https://www.mipi.org/specifications/csi-2), [D-PHY](https://www.mipi.org/specifications/d-phy), [C-PHY](https://www.mipi.org/specifications/c-phy)
- [Linux media userspace API](https://docs.kernel.org/userspace-api/media/), [DMA API](https://docs.kernel.org/core-api/dma-api.html), [DMA-BUF](https://docs.kernel.org/driver-api/dma-buf.html)
- [Devicetree specification](https://devicetree-specification.readthedocs.io/)
- [Android camera architecture](https://source.android.com/docs/core/camera), [Automotive EVS](https://source.android.com/docs/automotive/evs)
- [QNX documentation](https://www.qnx.com/developers/docs/)
- Consult exact GMSL2 serializer/deserializer datasheets, authorized Qualcomm AIS/QCarCam BSP documentation and ISO 26262 safety work products. Public links and proprietary configurations have not been independently verified in this revision.


