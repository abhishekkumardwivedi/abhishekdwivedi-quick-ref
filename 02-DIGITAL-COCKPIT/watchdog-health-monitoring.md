# Watchdog and Health Monitoring

[Home](../README.md) · [Back to Architecture](README.md) · [CV](../CV-Abhishek-Dwivedi.md)

**Driver health means that requested work completes correctly and on time.** A camera driver can keep answering IPC while its ISP write master stops delivering frames. A CPU watchdog can remain fully serviced throughout that failure.

> Reference design for a Qualcomm-class cockpit with QNX host, Android Automotive guest, external safety MCU (VIP/IoC) and safety PMIC. Confirm watchdog ownership, clocks, reset scope, signal wiring and fault reactions against the target BSP, schematic and safety concept.

## 1. Who supervises whom?

Solid arrows carry progress evidence or watchdog service. Dashed arrows show fault reactions. The MCU uses its own timeout even if the SoC can no longer report a fault.

```mermaid
flowchart TD
 subgraph guest["Android Automotive guest"]
  A["Apps, system_server, HALs"] --> G["Guest health service"]
  K["Kernel and virtual drivers"] --> G
  G --> V["Virtual watchdog driver"]
 end
 subgraph host["QNX host and hypervisor"]
  V --> Q["Virtual watchdog device"]
  Q -. expiry .-> R["VM recovery policy"]
  R --> H["System health manager"]
  D["Physical drivers and AIS"] --> M["Host progress checks"]
  C["Cluster and display services"] --> M
  M --> H
  H --> P["Trusted watchdog owner"]
 end
 subgraph soc["Application SoC hardware"]
  P -->|conditional refresh| W["Physical watchdog"]
  W -. bark .-> B["Pre-timeout IRQ and crash capture"]
  W -. bite .-> S["Reset controller"]
 end
 subgraph vip["Safety MCU"]
  H -->|sequence and health over SPI| T["Independent message deadline"]
  T -. timeout .-> F["Safety manager"]
  F -. reset request .-> S
  F -.-> X["Vehicle-specific safety action"]
  T --> U["Supervised MCU tasks"]
  U --> L["AUTOSAR WdgM and WdgIf"]
  L --> I["MCU internal watchdog"]
  I -. expiry .-> Y["MCU reset"]
 end
 subgraph pmic["External safety PMIC"]
  L -->|external driver| E["Window or question-and-answer watchdog"]
  E -. failure threshold .-> Z["Fail-safe logic"]
  O["Voltage and thermal monitors"] -.-> Z
  Z -. reset output .-> Y
  Z -. safety output .-> X
 end
 classDef timer fill:#ffedd5,stroke:#c2410c,color:#431407
 classDef action fill:#fee2e2,stroke:#b91c1c,color:#450a0a
 classDef monitor fill:#dbeafe,stroke:#1d4ed8,color:#172554
 class W,I,E,Q timer
 class X,Y,S,R action
 class G,H,M,T,L monitor
```

| Failed component | Observer still expected to run | Decision |
|---|---|---|
| Android service | Guest supervisor | Restart service and validate output |
| Guest OS | Host virtual watchdog | Contain or restart guest, preserve host functions |
| Camera hardware or driver | Independent host monitor | Invalidate stale output and isolate affected stream |
| QNX host | Physical watchdog and external MCU | Enforce configured reset and external reaction |
| SoC including its timer | External MCU | Detect lost progress using its own clock |
| MCU software | MCU watchdog and PMIC | Apply configured reset or safety output |

A healthy MCU may continue servicing its PMIC while handling a failed SoC. Stopping every watchdog together can remove the controller needed for recovery. Check shared power, clocks, reset lines and communication dependencies before claiming independence.

## 2. Driver supervision in the camera path

```mermaid
flowchart TD
 subgraph capture["Capture and memory"]
  A["Sensor and GMSL2 link"] --> B["CSI-PHY and CSID"]
  B --> C["IFE / ISP write master"]
  C -->|DMA via SMMU and NoC| D["DDR buffer pool"]
 end
 subgraph delivery["Delivery and presentation"]
  D -->|completed buffer| E["Driver and AIS / QCarCam"]
  E --> F["Client and compositor"]
  F -->|buffer and fence| G["DPU scanout and panel link"]
 end
 A -. frame ID and link lock .-> H["Capture checks"]
 B -. ECC and CRC .-> H
 C -. SOF and EOF .-> H
 C -. write completion IRQ .-> I["Transfer checks"]
 J["SMMU and bus faults"] --> I
 D -. ownership and queue depth .-> I
 E -. delivery deadline .-> K["Presentation checks"]
 G -. presented buffer ID .-> K
 H --> M["Independent stream monitor"]
 I --> M
 K --> M
 M --> N["Safety reaction and fault report"]
 M --> R["Bounded recovery and revalidation"]
```

Track each stream by camera ID, virtual channel and stream generation. Correlate sensor sequence, acquisition timestamp, DMA completion, delivery and presented buffer. A recycled buffer address cannot identify a frame.

| Last evidence still advancing | First missing evidence | Inspect next |
|---|---|---|
| Stream request accepted | First start of frame (SOF) | Sensor configuration, link lock, lane status, virtual channel |
| SOF and end of frame (EOF) | DMA completion | Queued buffers, write-master status, IRQ masking, SMMU fault address and stream ID |
| Hardware completion | Driver dequeue | ISR, deferred worker, locks, queue ownership |
| Driver dequeue | AIS delivery | IPC backpressure, buffer leaks, service scheduling |
| AIS delivery | New presented frame | Acquire fence, compositor, plane assignment and scanout |
| All downstream counters | Fresh source evidence | Sensor metadata, replay or stale content upstream |

**Worked example.** At 30 FPS the nominal period is 33.3 ms. If SOF advances three times while completed writes stay flat, first establish whether buffers were queued. An empty queue points toward starvation. With pending work, compare hardware completion status with the IRQ count. A completed write with no handler activity points toward interrupt delivery. A pending write with a matching SMMU fault points toward mapping or access permissions. Three frames here illustrate diagnosis, not a production deadline.

VSync can repeat a stale buffer. A presentation event also cannot prove that the panel emitted the intended image. Use panel feedback where required and available. Identical pixels can be legitimate in a stationary scene.

### Implementation pattern

Publish progress from completion paths. Run the check outside the worker being monitored. Use a consistent snapshot and a monotonic timebase. A blocked snapshot read must itself have a deadline.

```text
on stream start:
    assign new generation, clear old progress, arm first-frame deadline
on completion:
    reject old generations and duplicate sequence numbers
    publish stage, generation, sequence and monotonic timestamp

on independent supervision tick:
    if stream is required but inactive: report missing stream
    if intentionally inactive: skip periodic frame checks
    if snapshot unavailable or stale: report lost supervision
    if fatal hardware fault latched: request immediate containment
    if first frame missing past startup deadline: report startup fault
    if streaming and SOF overdue: report capture timeout
    if buffers exhausted past allowance: report starvation
    if oldest pending write overdue: report transfer timeout
    if completed frame overdue for delivery: report service timeout
    if displayed source age exceeds limit: invalidate stale output
```

Evaluate presentation age independently of upstream errors. A failure to read driver state must never suppress the stale-image reaction.

## 3. Physical watchdog, bark and bite

```mermaid
flowchart LR
 A["Watchdog clock"] --> C["Counter"]
 D["Owner writes WDT_RST"] -->|refresh| C
 C --> B["WDT_BARK_TIME"]
 C --> T["WDT_BITE_TIME"]
 B --> I["IRQ via GIC"]
 I --> L["Best-effort dump"]
 T --> R["Hardware reset request"]
```

The upstream Qualcomm example enables the timer through `WDT_EN` and programs the two thresholds in clock ticks. Bark is a pre-timeout notification where supported. Bite can assert without CPU interrupt handling if the clock and reset path remain operational.

| Time since last refresh, illustrative | Event |
|---|---|
| 0 ms | Owner accepts fresh health evidence and refreshes |
| 500 ms | Expected refresh missed |
| 2,000 ms | Bark attempts to capture CPU state, stacks and last progress |
| 3,000 ms | Bite requests reset even if the bark handler never ran |

The example leaves at most one second for diagnostics. Keep capture bounded and preserve reset cause before boot software clears it. Confirm whether the reset affects an application domain, the full SoC or other hardware.

## 4. MCU and external watchdog

```mermaid
flowchart TD
 A["Task checkpoints"] --> B["Alive count"]
 A --> C["Deadline between checkpoints"]
 A --> D["Logical execution order"]
 B --> E["WdgM local and global status"]
 C --> E
 D --> E
 E --> F["WdgIf trigger condition"]
 F --> G["Internal Wdg driver"]
 F --> H["External Wdg driver"]
 G --> I["MCU watchdog"]
 H --> J["PMIC via GPIO or SPI"]
```

- **Alive supervision** checks execution counts in a reference interval.
- **Deadline supervision** checks elapsed time between defined checkpoints. Also cover missing completion with a timeout mechanism.
- **Logical supervision** checks allowed transitions, such as request → validate → apply → confirm.

A conventional timer detects missed service. A window watchdog also rejects early service. A question-and-answer device checks a computed response under device-specific timing rules. Tie service authorization to supervised work so a free-running SPI task cannot hide failed application tasks.

For SoC-to-MCU monitoring, check sequence progression, message integrity, operating mode and arrival deadline against MCU time. Distinguish a lost link from a reported function failure in diagnostics.

## 5. Other driver checks

| Subsystem | Progress and error evidence | Recovery scope to evaluate |
|---|---|---|
| Adreno GPU / DPU | Fence age, command retirement, underruns, presented ID | Context, engine or display path |
| Hexagon DSP / NPU | RPC deadlines, firmware heartbeat, inference completion | Session or subsystem restart |
| Video codec / crypto | Outstanding jobs and completion queue | Session or engine |
| SMMU / NoC / DDR | Translation faults, bus timeout, ECC syndrome | Isolate client or escalate memory fault |
| PCIe / UFS / USB | Link state, command timeout, endpoint errors | Endpoint, link or controller |
| Ethernet / CAN | TX completion, bus-off, signal age and rolling counter | Interface or function degradation |
| I²C / SPI / mailbox | Stuck bus, transfer completion, acknowledgment sequence | Peripheral, bus or IPC channel |
| CPU / OS | Scheduling progress, lockups, hung tasks, RCU stalls where supported | Process, VM or host |
| Clocks / power | PLL lock, rail status, thermal limits | Clock domain, throttling or shutdown |

## 6. Recovery and validation

For each safety goal, budget worst-case detection, scheduling, communication and reaction time within the fault tolerant time interval (FTTI). Include retries only if they delay the required safety action. A successful reboot alone does not establish functional recovery.

1. Apply the defined safety reaction within budget. For a reversing view, this may require suppressing stale imagery and indicating unavailability.
2. Preserve timestamps, last successful checkpoints, stream ID, buffer ownership, error registers and reset cause.
3. Choose the smallest effective recovery scope. Quiesce DMA before reclaiming buffers. Check shared hardware dependencies before a reset.
4. Require fresh end-to-end evidence before restoring the function. Bound retries and retain fault history across reboot to detect reset loops.

| Bench test | Expected evidence |
|---|---|
| Hold client buffers | Queue depletion identified separately from a DMA stall |
| Stop guest watchdog refresh | Host detects expiry while cluster supervision continues |
| Freeze SoC health sequence but keep SPI traffic flowing | MCU rejects stale progress |
| Prevent bark handling on a test target | Independent trace records bite and reset scope |
| Exercise early, late and incorrect PMIC service | Device status and outputs follow configured failure policy |
| Suspend, resume, update and bootloader handover | Explicit owner and deadlines in each mode, no unbounded gap |

Record fault injection time, detection time, observable safety action and recovery time separately. Verify outputs using an observer outside the failed domain.

## Related architecture

[Camera](camera-pipeline.md) · [Display](display-pipeline.md) · [QNX](qnx.md) · [Hypervisor](hypervisor.md) · [AUTOSAR](autosar.md) · [Kernel](kernel.md) · [Qualcomm SoC](Qualcomm-SoC.md) · [Power](power-management.md) · [Functional safety](functional-safety.md) · [Diagnostics](diagnostics.md)

## Primary references

- [Linux Qualcomm watchdog driver](https://github.com/torvalds/linux/blob/master/drivers/watchdog/qcom-wdt.c)
- [QNX Hypervisor for Safety 7.1 watchdogs](https://www.qnx.com/developers/docs/7.1/com.qnx.doc.hypervisor.safety.user/topic/qhs/watchdog.html)
- [AUTOSAR Classic Watchdog Manager R22-11](https://www.autosar.org/fileadmin/standards/R22-11/CP/AUTOSAR_SWS_WatchdogManager.pdf)
- [TI TPS65381-Q1 and TPS65381A-Q1 safety manual](https://www.ti.com/lit/fs/slva528d/slva528d.pdf)
