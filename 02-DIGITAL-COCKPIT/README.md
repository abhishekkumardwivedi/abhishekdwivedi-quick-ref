# Digital Cockpit Architecture

[Home](../README.md) · [CV](../CV-Abhishek-Dwivedi.md)

Conceptual product decomposition and cross-cutting engineering concerns (not a strict runtime deployment diagram).

<table width="100%">
  <tr>
    <th align="center" colspan="5"><a href="digital-cockpit-architecture.md"><strong>End-to-End Digital Cockpit Architecture</strong></a></th>
  </tr>
  <tr>
    <th align="center" colspan="4">Vehicle and External Ecosystem</th>
    <td align="center" valign="middle" rowspan="14" width="23%"><strong>Cross-Cutting Concerns</strong><p><a href="functional-safety.md"><strong>Functional Safety</strong></a></p><p><a href="cybersecurity.md"><strong>Cybersecurity</strong></a></p><p><a href="memory-management.md"><strong>Memory Management</strong></a></p><p><a href="power-management.md"><strong>Power Management</strong></a></p><p><a href="debugging.md"><strong>Debugging</strong></a></p></td>
  </tr>
  <tr>
    <td align="center" valign="middle"><a href="vehicle-architecture.md"><strong>Vehicle Architecture</strong></a></td>
    <td align="center" valign="middle"><a href="external-systems.md"><strong>External Systems</strong></a></td>
    <td align="center" valign="middle"><a href="diagnostics.md"><strong>Diagnostics</strong></a></td>
    <td align="center" valign="middle"><a href="ota.md"><strong>OTA</strong></a></td>
  </tr>
  <tr>
    <th align="center" colspan="4">Product Functions and Services</th>
  </tr>
  <tr>
    <td align="center" valign="middle" colspan="2"><a href="camera-orchestration.md"><strong>Camera Orchestration</strong></a></td>
    <td align="center" valign="middle"><a href="vehicle-signals.md"><strong>Vehicle Signals</strong></a></td>
    <td align="center" valign="middle"><a href="android-internals.md#car-service-vhal-and-vehicle-properties"><strong>VHAL / Car Service</strong></a></td>
  </tr>
  <tr>
    <th align="center" colspan="4">Multimedia and Data Pipelines</th>
  </tr>
  <tr>
    <td align="center" valign="middle"><a href="camera-pipeline.md"><strong>Camera</strong></a></td>
    <td align="center" valign="middle"><a href="display-pipeline.md"><strong>Display</strong></a></td>
    <td align="center" valign="middle"><a href="audio-pipeline.md"><strong>Audio</strong></a></td>
    <td align="center" valign="middle"><a href="multimedia-pipeline.md"><strong>Multimedia</strong></a></td>
  </tr>
  <tr>
    <th align="center" colspan="4">Operating Systems and Software Platforms</th>
  </tr>
  <tr>
    <td align="center" valign="middle" colspan="2"><a href="android-internals.md"><strong>Android / AAOS</strong></a><br><sub><a href="android-internals.md#binder-ipc-aidl-and-hidl">Binder · AIDL · HIDL</a> · <a href="android-internals.md#hal-treble-and-vintf">HAL</a></sub></td>
    <td align="center" valign="middle"><a href="qnx.md"><strong>QNX</strong></a></td>
    <td align="center" valign="middle"><a href="autosar.md"><strong>AUTOSAR</strong></a></td>
  </tr>
  <tr>
    <th align="center" colspan="4">Virtualization and Platform Software</th>
  </tr>
  <tr>
    <td align="center" valign="middle" colspan="2"><a href="hypervisor.md"><strong>Hypervisor</strong></a></td>
    <td align="center" valign="middle"><a href="kernel.md"><strong>Kernel</strong></a></td>
    <td align="center" valign="middle"><a href="devicetree.md"><strong>Device Tree</strong></a></td>
  </tr>
  <tr>
    <th align="center" colspan="4">Hardware and Compute</th>
  </tr>
  <tr>
    <td align="center" valign="middle" colspan="2"><a href="Qualcomm-SoC.md"><strong>Qualcomm SoC</strong></a></td>
    <td align="center" valign="middle" colspan="2"><a href="cpu-gpu-dsp-npu.md"><strong>CPU · GPU · DSP · NPU</strong></a></td>
  </tr>
  <tr>
    <th align="center" colspan="4">Platform Initialization</th>
  </tr>
  <tr>
    <td align="center" valign="middle" colspan="4"><a href="bootloader.md"><strong>Bootloader</strong></a><br><sub><a href="bootloader.md#boot-rom-and-boot-chain">Boot chain</a> · <a href="bootloader.md#qualcomm-platform-boot-stages">Qualcomm boot stages</a> · <a href="bootloader.md#uefi-and-u-boot">UEFI / U-Boot</a> · <a href="bootloader.md#secure-boot-avb-and-rollback-protection">Secure boot</a></sub></td>
  </tr>
</table>

Select a block to open its document or a smaller link to jump directly to a section.
