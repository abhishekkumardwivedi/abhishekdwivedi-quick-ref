<!--
PDF export: this CV uses standard Markdown plus a compact A4 print style.
For best results use a Markdown-to-HTML/PDF exporter that honors inline CSS;
print at 100% on A4 with the header/footer option disabled.
If using Pandoc: pandoc "CV-Abhishek-Dwivedi.md" -s -M pagetitle="CV - Abhishek Kumar Dwivedi" -o cv.html
Open cv.html in a browser and print to PDF. Fonts are used when installed.
-->

<style>
@page { size: A4; margin: 6.5mm; }
body {
  font-family: Calibri, Carlito, Arial, sans-serif;
  font-size: 9.5pt;
  line-height: 1.19;
  color: #000;
}
.cv-header { text-align: center; margin: 3mm 0 5pt; padding-bottom: 5pt; border-bottom: 1pt solid #888; }
.cv-header h1 {
  font-family: Merriweather, Georgia, serif;
  font-size: 14pt;
  font-weight: 700;
  margin: 0 0 2pt;
  line-height: 1.2;
  border: none;
}
.cv-header p { margin: 0; }
.cv-tagline { font-family: Merriweather, Georgia, serif; font-size: 7pt; line-height: 1.35; }
.cv-profile, .cv-contact { font-family: "EB Garamond", Garamond, Georgia, serif; font-size: 8pt; line-height: 1.22; }
.cv-contact a { color: #1155cc; text-decoration: underline; }
h2 {
  font-family: Roboto, Arial, sans-serif;
  font-size: 9.5pt;
  font-weight: 700;
  color: #4a86e8;
  border: none;
  margin: 17pt 0 7pt;
  line-height: 1.15;
  break-after: avoid;
  page-break-after: avoid;
}
h3 {
  font-family: Roboto, Arial, sans-serif;
  font-size: 9.5pt;
  font-weight: 700;
  color: #000;
  margin: 12pt 0 2pt;
  line-height: 1.19;
  break-after: avoid;
  page-break-after: avoid;
}
p { margin: 0 0 9pt; }
h3 + p { margin: 0 0 2pt; }
ul { list-style-type: disc; padding-left: 27pt; margin: 2pt 0 9pt 9pt; }
li { margin: 0; padding-left: 0; break-inside: avoid; page-break-inside: avoid; }
li p { margin: 0; }
strong { font-weight: 700; }
@media print {
  html, body { margin: 0 !important; padding: 0 !important; max-width: none !important; width: auto !important; background: #fff; }
  body { print-color-adjust: exact; -webkit-print-color-adjust: exact; }
  h2, h3 { break-after: avoid; }
}
</style>

<div class="cv-header" style="text-align:center">
<h1>ABHISHEK KUMAR DWIVEDI</h1>
<p class="cv-tagline"><strong>Principal Architect - Automotive Digital Cockpit | End-to-End System Engineering, Embedded Platforms &amp; Product Strategy</strong></p>
<p class="cv-profile">20 Years • C/C++ • Embedded Linux &amp; Yocto • Android/AAOS • Qualcomm SoC &amp; BSP • Camera &amp; Edge AI • ASIL &amp; ISO 21434 • BOM Optimization</p>
<p class="cv-contact">Bangalore, India | +91-9886172376 | <a href="mailto:abhishekkumardwivedi@gmail.com">abhishekkumardwivedi@gmail.com</a> | <a href="https://in.linkedin.com/in/abhishekkumardwivedi">https://in.linkedin.com/in/abhishekkumardwivedi</a></p>
</div>



Principal Architect with 20 years of experience leading end to end system and software architecture for digital cockpit and embedded compute platforms. At Aptiv, I drive SYS and SWE layer architecture across Automotive SPICE programs owning Hardware Software Interfaces, Qualcomm SoC partitioning (CPU/GPU/DSP/NPU), BSP/AAOS integration, and ASIL functional safety and cybersecurity compliance across the V-cycle. I lead complex product domains including resource constrained camera pipelines, system security, and memory/compute optimization while driving architectural trade off analyses and product cost optimization through engineering and BoM recommendations.

Backed by prior engineering leadership at Harman, Linaro/Google, Samsung, and Kyocera alongside an MSc in Strategic Entrepreneurship and Innovation (King’s College London) and a bootstrapped hardware venture spanning PCB design, CAD modelling, and supplier engagement I align technical decisions across hardware, software, safety, and commercial viability to deliver production-ready automotive and edge AI systems. I also contribute to internal R&D on next-generation product scaling, advancing AI pipelines across perception, planning, and compute layers, including world-model architectures.

## EDUCATION

### MSc, Strategic Entrepreneurship & Innovation | King’s College London, UK | 2021 – 2022

*Technology Innovation | Venture & Product Strategy | Corporate Entrepreneurship*

- **E-Mobility Product & Scaleup Strategy**: Developed and pitched an end to end e-mobility venture concept covering product strategy, supplier ecosystem design, stakeholder alignment, and a phased scaleup roadmap toward autonomous mobility.
- **Commercial & Organizational Strategy**: Focused on technology commercialization, corporate entrepreneurship, and organizational strategy culminating in a master’s thesis examining organizational strategy and execution dynamics.

### BE, Telecommunications | KLE College of Engineering & Technology, Belgaum, India | 2001 – 2005

## PROFESSIONAL EXPERIENCE

### APTIV, India | Principal Architect | Jan 2025 - Present

*Automotive Digital Cockpit | Camera pipeline | Vehicle Systems and functional safety*

- **System & Subsystem Architecture:** Lead end-to-end architecture for automotive digital cockpits spanning vehicle interfaces, multi-camera systems, compute platforms, connectivity, UDS diagnostics, functional safety, cybersecurity, and intelligent in-cabin features.
- **Requirements & Vehicle Integration:** Translate vehicle-level product features into system concepts, subsystem architectures, Hardware-Software Interfaces (HSI), and ECU/vehicle-signal specifications across hardware and software teams.
- **Compute & Virtualization:** Direct technical architecture and performance/memory optimization across Qualcomm SoCs, BSP, Android Automotive OS (AAOS), hypervisor virtualization, and inter-processor/multi-OS RPC communication.
- **Safety-Critical Camera Pipelines:** Architect resource-constrained camera pipelines from functional concept through ASIL-oriented HW/SW safety constraints, analyzing hardware interconnections and supporting electronics dependencies.
- **Commercial & BOM Optimization:** Drive cross-domain trade-off analyses and product cost optimization through architectural alternatives, resource partitioning, and Bill of Materials (BOM) recommendations.
- **In-Cabin AI & Next-Gen R&D:** Define service and signal interfaces for AI-based in-cabin assistants, while contributing to internal R&D on next-generation perception, planning, and world-model compute pipelines.
- **Cross-Functional Governance:** Lead architecture reviews, technical gap assessments, and complex root-cause resolution across internal software/hardware teams and external silicon/tier-2 suppliers.

### HARMAN, India | Principal Engineer II | Dec 2022 - Jan 2025

*Automotive Digital Cockpit | Platform & Cybersecurity*

- **End-to-End Platform & Security Leadership:** Led system level engineering and cybersecurity architecture through planning to post production iterating systems, across multi OS automotive digital cockpit platforms running Android/AOSP, Yocto Linux, and QNX.
- **Product Lifecycle & Manufacturing Security:** Defined full lifecycle security architecture spanning secure boot, SWDL/OTA, UDS diagnostics, manufacturing flashing and diag, media interfaces, and in vehicle networking.
- **Heterogeneous Compute & Isolation:** Architected cross processor security boundaries spanning Linux kernels, Trusted Execution Environments (TEE), SELinux, hypervisor virtualization, and low-level hardware interfaces.
- **Regulatory & Standards Compliance:** Engineered system and software architectures compliant with ISO 21434 and UN R155 automotive cybersecurity frameworks, translating threat analysis (TARA) into verifiable technical controls.
- **Hardware-Software Interface Governance:** Drove integration and boundary resolution across diagnostics, wireless connectivity (Wi-Fi/Bluetooth), and peripheral buses (I2C, SPI) in close alignment with hardware and platform teams.
- **Cross-Domain Issue Resolution:** Partnered with hardware, diagnostics, connectivity, and Tier-1/OEM engineering teams to diagnose and resolve complex cross-domain system bottlenecks.

### AMD — Automotive BSP & Virtualisation

- Android and Linux BSP development for virtualised automotive environments using **QEMU, Xen and VirtIO**.
- Worked across Android I/O, BIOS/GRUB, hypervisor, inter-processor communication and system performance.

### TECHNICOLOR, India | Principal Engineer | Jul 2020 – Jul 2021

*Android TV / Embedded Product Platform*

- **Multi-Product Platform & Partner Leadership:** Served as Technical Lead for Android TV platforms across multiple commercial product lines, primary technical Single Point of Contact (SPOC) for silicon and ecosystem partners including Broadcom and Netflix.
- **Productization & Backlog Strategy:** Shaped productization strategy, technical roadmap alignment, and backlog prioritization across engineering teams and external partners to accelerate commercial readiness.
- **Cross-Layer System & Hardware Resolution:** Directed root-cause resolution across full-stack platform boundaries spanning Android framework, HAL, multimedia/codec pipelines, DRM/content security, display subsystems, and power management.
- **Full-Stack Engineering Leadership:** Provided hands-on architectural and code leadership across C++, Java, and core Android platform components to unblock critical release milestones.

### Independent Consultant & Founder | Product Engineering & Embedded Systems | Jul 2016 – Jul 2020

*Connected Devices | Edge AI & Computer Vision | Hardware-Software Productization*

- **End-to-End Product Development (Bootstrapped Venture):** Founded and built connected IoT and computer-vision edge-AI hardware prototypes—owning full-stack system architecture across PCB design, mechanical CAD modelling, embedded firmware, and Linux/Android software.
- **Supplier Engagement & BOM Management:** Led component selection, Bill of Materials (BOM) optimization, and direct engagement with hardware/manufacturing suppliers to balance unit cost, power budgets, and producibility.
- **Automotive & Embedded Consulting:** Delivered specialized architecture and platform engineering across automotive infotainment, Embedded Linux, Android framework/BSP, and connected-device programs for enterprise clients.
- **Customer Scoping & Commercial Execution:** Managed client technical discovery, solution estimation, architectural trade-offs, and milestone delivery from initial concept through working hardware/software prototypes.

### Robert Bosch | Embedded Android Platform

*Qualcomm BSP Bring-Up | Hardware-Software Debugging | Edge AI & Audio*

- **Qualcomm BSP & Peripheral Bring-Up:** Executed end-to-end Android/Linux Board Support Package (BSP) and hardware bring-up across bootloaders, Linux kernels, device trees, displays, cameras, and sensor subsystems.
- **Board-Level Hardware-Software Debugging:** Diagnosed and resolved low-level hardware-software integration issues using electrical schematics, I2C bus protocol analysis, and lab instrumentation probes.
- **On-Device Edge AI & Audio Processing:** Implemented embedded AI pipelines including YOLO based computer vision, Recurrent Neural Network (RNN) wake-word detection, and directional vocal focus (beamforming).
- **Android Framework & Device Control:** Architected Android framework services and HAL/system interfaces to enable reliable hardware device-control functionality.

### LINARO, UK and Google, US| Consultant Engineer – Android Platform | Jan 2015 – Jun 2016

*Google Project Ara | Modular Hardware-Software Architecture | Android OS & BSP*

- **Modular Platform Architecture (Concept to Implementation):** Engineered core platform architecture for Google’s flagship modular smartphone initiative (Project Ara), bridging Linaro BSP, Android OS, and cloud services from initial concept through production-grade implementation.
- **Full-Stack Android & Hardware Interface Engineering:** Designed and implemented system services, JNI bindings, AIDL/HAL layers, Binder IPC, and native daemons to enable dynamic detection and lifecycle management of hot-swappable hardware modules.
- **Cross-Domain & On-Site Google Mountain View Collaboration:** Worked directly across Android framework, Linux kernel, MCU firmware, hardware, and cloud engineering teams—including multiple on-site engineering sprints at Google’s Mountain View headquarters—to align cross-boundary interfaces and resolve system-level integration bottlenecks.

## EARLIER EXPERIENCE

- **Hughes Systique — Principal Engineer | 2013 – 2015 :** Android RIL • Telephony • Audio • Xen Hypervisor • C/C++
- **Collabera — Lead Engineer | 2011 – 2013 :** Android for Automotive • BSP • Kernel • Connectivity• Board Bring-up
- **Samsung — Senior Software Engineer | 2008 – 2011 :** ARM / Qualcomm Firmware • Trace32 • RAM Dump Debugging
- **Kyocera — Software Engineer | 2006 – 2008 :** Qualcomm / ARM Firmware • C • Low-Level Platform Debugging
- **Multilink - Trainee Engineer | 2006 :** two-wheeler ECU**,** electronic circuit through and PCB design and development.

## TECHNICAL SKILLS & DOMAIN APPENDIX

- **Embedded & Platform Engineering:** Yocto, Linux Kernel, Device Drivers, Bootloaders, HAL, HW/SW Integration
- **Automotive & Software-Defined Vehicles:** EE Architecture,ECU interface, Vehicle Networks, video pipeline, Diagnostics, OTA/SWDL
- **Edge AI & Accelerated Computing:** Computer Vision, Perception, Sensor Fusion, Camera Pipelines, On-Device Inference
- **Hardware, Safety & Security:** Electronics Design Review, CSI-2, SerDes, I²C/SPI/UART/USB, Functional Safety, SOTIF, ISO 21434.
