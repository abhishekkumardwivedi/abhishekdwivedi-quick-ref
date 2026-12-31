# Digital Cockpit Architecture

[Home](../README.md) · [CV](../CV-Abhishek-Dwivedi.md)

Conceptual product decomposition and cross-cutting engineering concerns (not a strict runtime deployment diagram).

<p align="center">
  <a href="digital-cockpit-architecture.md"><img src="../.github/quick-ref/02-digital-cockpit/end-to-end-digital-cockpit-architecture-47.svg" alt="End-to-End Digital Cockpit Architecture" width="710" height="78"></a>
</p>

<table><tr><td width="78%" valign="top">
<p align="center"><strong>Vehicle and External Ecosystem</strong></p>
<p align="center">
  <a href="vehicle-architecture.md"><img src="../.github/quick-ref/02-digital-cockpit/vehicle-architecture-53.svg" alt="Vehicle Architecture" width="132" height="70"></a>
  <a href="external-systems.md"><img src="../.github/quick-ref/02-digital-cockpit/external-systems-54.svg" alt="External Systems" width="132" height="70"></a>
  <a href="diagnostics.md"><img src="../.github/quick-ref/02-digital-cockpit/diagnostics-55.svg" alt="Diagnostics" width="132" height="70"></a>
  <a href="ota.md"><img src="../.github/quick-ref/02-digital-cockpit/ota-56.svg" alt="OTA" width="132" height="70"></a>
</p>
<p align="center"><strong>Product Functions and Services</strong></p>
<p align="center">
  <a href="camera-orchestration.md"><img src="../.github/quick-ref/02-digital-cockpit/camera-orchestration-57.svg" alt="Camera Orchestration" width="270" height="70"></a>
  <a href="vehicle-signals.md"><img src="../.github/quick-ref/02-digital-cockpit/vehicle-signals-58.svg" alt="Vehicle Signals" width="132" height="70"></a>
  <a href="android-internals.md#car-service-vhal-and-vehicle-properties"><img src="../.github/quick-ref/02-digital-cockpit/vhal-car-service-59.svg" alt="VHAL / Car Service" width="132" height="70"></a>
</p>
<p align="center"><strong>Multimedia and Data Pipelines</strong></p>
<p align="center">
  <a href="camera-pipeline.md"><img src="../.github/quick-ref/02-digital-cockpit/camera-60.svg" alt="Camera" width="132" height="70"></a>
  <a href="display-pipeline.md"><img src="../.github/quick-ref/02-digital-cockpit/display-61.svg" alt="Display" width="132" height="70"></a>
  <a href="audio-pipeline.md"><img src="../.github/quick-ref/02-digital-cockpit/audio-62.svg" alt="Audio" width="132" height="70"></a>
  <a href="multimedia-pipeline.md"><img src="../.github/quick-ref/02-digital-cockpit/multimedia-63.svg" alt="Multimedia" width="132" height="70"></a>
</p>
<p align="center"><strong>Operating Systems and Software Platforms</strong></p>
<p align="center">
  <a href="android-internals.md"><img src="../.github/quick-ref/02-digital-cockpit/android-aaos-64.svg" alt="Android / AAOS" width="270" height="70"></a>
  <a href="qnx.md"><img src="../.github/quick-ref/02-digital-cockpit/qnx-65.svg" alt="QNX" width="132" height="70"></a>
  <a href="autosar.md"><img src="../.github/quick-ref/02-digital-cockpit/autosar-66.svg" alt="AUTOSAR" width="132" height="70"></a>
</p>
<p align="center"><sub><a href="android-internals.md#binder-ipc-aidl-and-hidl">Binder · AIDL · HIDL</a> · <a href="android-internals.md#hal-treble-and-vintf">HAL</a></sub></p>
<p align="center"><strong>Virtualization and Platform Software</strong></p>
<p align="center">
  <a href="hypervisor.md"><img src="../.github/quick-ref/02-digital-cockpit/hypervisor-67.svg" alt="Hypervisor" width="270" height="70"></a>
  <a href="kernel.md"><img src="../.github/quick-ref/02-digital-cockpit/kernel-68.svg" alt="Kernel" width="132" height="70"></a>
  <a href="devicetree.md"><img src="../.github/quick-ref/02-digital-cockpit/device-tree-69.svg" alt="Device Tree" width="132" height="70"></a>
</p>
<p align="center"><strong>Hardware and Compute</strong></p>
<p align="center">
  <a href="Qualcomm-SoC.md"><img src="../.github/quick-ref/02-digital-cockpit/qualcomm-soc-70.svg" alt="Qualcomm SoC" width="270" height="70"></a>
  <a href="cpu-gpu-dsp-npu.md"><img src="../.github/quick-ref/02-digital-cockpit/cpu-gpu-dsp-npu-71.svg" alt="CPU · GPU · DSP · NPU" width="270" height="70"></a>
</p>
<p align="center"><strong>Platform Initialization</strong></p>
<p align="center">
  <a href="bootloader.md"><img src="../.github/quick-ref/02-digital-cockpit/bootloader-72.svg" alt="Bootloader" width="546" height="70"></a>
</p>
<p align="center"><sub><a href="bootloader.md#boot-rom-and-boot-chain">Boot chain</a> · <a href="bootloader.md#qualcomm-platform-boot-stages">Qualcomm boot stages</a> · <a href="bootloader.md#uefi-and-u-boot">UEFI / U-Boot</a> · <a href="bootloader.md#secure-boot-avb-and-rollback-protection">Secure boot</a></sub></p>
</td><td width="22%" valign="top">
<p align="center"><strong>Cross-Cutting Concerns</strong></p>
<p align="center">
  <a href="functional-safety.md"><img src="../.github/quick-ref/02-digital-cockpit/functional-safety-48.svg" alt="Functional Safety" width="158" height="75"></a>
</p>
<p align="center">
  <a href="cybersecurity.md"><img src="../.github/quick-ref/02-digital-cockpit/cybersecurity-49.svg" alt="Cybersecurity" width="158" height="75"></a>
</p>
<p align="center">
  <a href="memory-management.md"><img src="../.github/quick-ref/02-digital-cockpit/memory-management-50.svg" alt="Memory Management, DMA, IOMMU and Cache Coherency" width="158" height="75"></a>
</p>
<p align="center"><sub><a href="camera-dma-boot-to-display.md">Camera DMA from boot to display</a> · <a href="cache-coherent-interconnect.md">Cache coherency and snooping</a></sub></p>
<p align="center">
  <a href="power-management.md"><img src="../.github/quick-ref/02-digital-cockpit/power-management-51.svg" alt="Power Management" width="158" height="75"></a>
</p>
<p align="center">
  <a href="debugging.md"><img src="../.github/quick-ref/02-digital-cockpit/debugging-52.svg" alt="Debugging" width="158" height="75"></a>
</p>
<p align="center"><sub><a href="watchdog-health-monitoring.md">Watchdog and Health Monitoring</a></sub></p>
</td></tr></table>

Select a block to open its document or a smaller link to jump directly to a section.
