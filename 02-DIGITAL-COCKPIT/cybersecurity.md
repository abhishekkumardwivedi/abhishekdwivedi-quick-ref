# Cybersecurity

[Home](../README.md) · [Back to Architecture](README.md) · [CV](../CV-Abhishek-Dwivedi.md)

## Cybersecurity Architecture

Conceptual capability map for automotive digital cockpit security; not a runtime data-flow diagram.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, Helvetica, sans-serif","fontSize":"16px","primaryTextColor":"#243447"}}}%%
block-beta
  columns 2
  gov["Governance, Standards & Compliance<br/>ISO/SAE 21434 · UN R155/R156 · CSMS · SUMS"]:2
  eng["Cybersecurity Engineering Lifecycle<br/>TARA · Goals · Requirements · Architecture · Verification"]:2
  app["Application & OS Security<br/>SELinux · Permissions · Binder IPC<br/>Linux hardening · Sandboxing · Hypervisor"]
  veh["Vehicle & Interface Security<br/>CAN / SecOC · Ethernet / TLS<br/>UDS / DoIP · Wi-Fi / BT / USB · IDS"]
  plat["Platform Security<br/>Secure boot · AVB · Anti-rollback<br/>TrustZone · TEE · KeyMint · RPMB"]
  crypto["Cryptography & Identity<br/>AES · RSA · ECC · SHA · PKI<br/>Provisioning · Authentication · Attestation"]
  hw["Hardware Security & Root of Trust<br/>HSM · eFuse / OTP · Secure ROM · SMMU · TRNG · Debug protection"]:2
  block:life:2
    columns 3
    dev["Development<br/>Secure coding<br/>SAST · DAST · SBOM"]
    mfg["Manufacturing<br/>Secure flashing<br/>Provisioning · Debug lock"]
    post["Post-production<br/>OTA · VSOC · CVE<br/>Incident response"]
  end
  classDef purple fill:#eee8fc,stroke:#c5b4e3,color:#503486,stroke-width:1px
  classDef blue fill:#e3edfc,stroke:#a4bde3,color:#234779,stroke-width:1px
  classDef green fill:#e1f3ee,stroke:#a4cfc1,color:#14554a,stroke-width:1px
  classDef cyan fill:#e4f3fa,stroke:#b1d6e6,color:#20546a,stroke-width:1px
  classDef slate fill:#e9edf3,stroke:#b3c0cf,color:#30445c,stroke-width:1px
  classDef amber fill:#fff2df,stroke:#e4c18d,color:#704713,stroke-width:1px
  class gov purple
  class eng blue
  class app,veh green
  class plat,crypto cyan
  class hw slate
  class dev,mfg,post amber
  style life fill:transparent,stroke:transparent
```

## Topic Index

[1. Cybersecurity Fundamentals](#1-cybersecurity-fundamentals) · [2. Automotive Threat Model and Attack Surface](#2-automotive-threat-model-and-attack-surface) · [3. Standards and Regulatory Compliance](#3-standards-and-regulatory-compliance) · [4. ISO/SAE 21434 Engineering Lifecycle](#4-isosae-21434-engineering-lifecycle) · [5. TARA and Risk Treatment](#5-tara-and-risk-treatment) · [6. Cybersecurity Architecture and Work Products](#6-cybersecurity-architecture-and-work-products) · [7. Cryptography Fundamentals](#7-cryptography-fundamentals) · [8. PKI and Key Lifecycle Management](#8-pki-and-key-lifecycle-management) · [9. Hardware Security and Root of Trust](#9-hardware-security-and-root-of-trust) · [10. Secure Boot and Chain of Trust](#10-secure-boot-and-chain-of-trust) · [11. TrustZone, TEE and Secure Storage](#11-trustzone-tee-and-secure-storage) · [12. Qualcomm Platform Security](#12-qualcomm-platform-security) · [13. Linux and Android Security](#13-linux-and-android-security) · [14. Hypervisor and Multi-OS Security](#14-hypervisor-and-multi-os-security) · [15. Vehicle Network Security](#15-vehicle-network-security) · [16. Diagnostics and UDS Security](#16-diagnostics-and-uds-security) · [17. Connectivity and External Interface Security](#17-connectivity-and-external-interface-security) · [18. Secure OTA and Software Updates](#18-secure-ota-and-software-updates) · [19. Manufacturing and Provisioning Security](#19-manufacturing-and-provisioning-security) · [20. Secure Software Development and SBOM](#20-secure-software-development-and-sbom) · [21. Cybersecurity Verification and Validation](#21-cybersecurity-verification-and-validation) · [22. Vulnerability Management and Incident Response](#22-vulnerability-management-and-incident-response) · [23. Post-Production and Decommissioning](#23-post-production-and-decommissioning) · [24. Architecture Trade-offs and Case Studies](#24-architecture-trade-offs-and-case-studies) · [25. Interview Questions and Answers](#25-interview-questions-and-answers) · [26. Quick Revision](#26-quick-revision) · [27. References](#27-references)

## 1. Cybersecurity Fundamentals

Cybersecurity protects assets against intentional or accidental compromise of security properties. In automotive systems the consequences can include physical harm, loss of vehicle function, privacy violations and financial loss.

| Property | Meaning | Cockpit example |
|---|---|---|
| Confidentiality | Prevent unauthorized disclosure | Protect paired-phone contacts |
| Integrity | Prevent or detect unauthorized modification | Verify camera configuration and firmware |
| Availability | Maintain required service | Preserve essential display functions under load |
| Authenticity | Verify origin or identity | Authenticate diagnostic tester |
| Accountability | Attribute actions to identities | Audit privileged service operations |
| Freshness | Reject stale or replayed messages | Vehicle signal freshness counter |

**Design principles:** least privilege, complete mediation, defense in depth, secure defaults, separation of duties, minimize attack surface, fail securely and recover safely. Authentication establishes identity; authorization decides permitted actions. Safety and security must be co-engineered: shutting down a compromised component may itself create a hazard.

A threat is a potential cause of harm; a vulnerability is a weakness; an attack exploits a weakness; risk combines consequences and likelihood/feasibility under the selected method. A control reduces risk, not necessarily to zero.

## 2. Automotive Threat Model and Attack Surface

Define the item boundary, assets, interfaces, operational environment, dependencies and assumptions before choosing controls.

| Boundary | Assets and exposure | Controls |
|---|---|---|
| Vehicle network | CAN signals, Ethernet services | Gateway filtering, authentication, rate limits |
| External interfaces | USB, Wi-Fi, Bluetooth, cellular | Protocol hardening, isolation, pairing policy |
| Android guest | Apps, Binder, media parsers | Sandbox, SELinux, permissions |
| Host / hypervisor | Cluster, shared memory, virtual devices | Partitioning, IOMMU, resource quotas |
| Hardware | Debug ports, storage, boot firmware | Secure boot, debug lifecycle, protected keys |
| Cloud / factory | Update signing, provisioning, diagnostics | PKI, HSM, access control, audit |

Use data-flow diagrams with trust boundaries; enumerate entry points, privileges, dependencies and plausible threat scenarios. STRIDE (spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege) helps brainstorm threats but does not replace automotive TARA.

Example: an untrusted media file is parsed in the IVI guest. A parser defect could compromise that process; excessive privileges or an exposed virtual device could increase the impact. Restrict parser privileges and guest-to-host interfaces independently.

## 3. Standards and Regulatory Compliance

| Framework | Purpose | Evidence |
|---|---|---|
| ISO/SAE 21434:2021 | Road vehicle cybersecurity engineering across lifecycle | TARA, requirements, verification, cybersecurity case |
| UN R155 | Vehicle type approval cybersecurity and CSMS requirements | OEM management system and vehicle-type evidence |
| UN R156 | Software update and SUMS requirements | Update governance, compatibility, integrity, records |
| ISO 24089:2023 | Road vehicle software update engineering | Update processes and engineering evidence |
| ISO 26262 | Functional safety | HARA, safety goals, safety case; coordinate with security |
| Automotive SPICE | Process capability assessment | Requirements, architecture, verification traceability |

CSMS = Cyber Security Management System; SUMS = Software Update Management System. ISO/SAE 21434 supports engineering evidence but does not itself grant regulatory type approval. Applicability of regulations depends on jurisdiction, vehicle category and approval dates. OEM owns vehicle-level approval; suppliers contribute agreed evidence and responsibilities via interface agreements.

## 4. ISO/SAE 21434 Engineering Lifecycle

| ISO/SAE 21434 clause | Focus |
|---|---|
| 5 | Organizational cybersecurity management |
| 6 | Project-dependent cybersecurity management |
| 7 | Distributed cybersecurity activities |
| 8 | Continual cybersecurity activities |
| 9 | Concept |
| 10 | Product development |
| 11 | Cybersecurity validation |
| 12 | Production |
| 13 | Operations and maintenance |
| 14 | End of cybersecurity support and decommissioning |
| 15 | TARA methods |

Concept: item definition, TARA, cybersecurity goals and concept. Development: refine requirements, allocate to architecture and components, implement and verify. Validation: demonstrate that cybersecurity goals are achieved in the intended operational context. Production: implement controlled provisioning and production processes. Operations: monitor, assess vulnerabilities, respond and update. End of support: communicate limitations and manage decommissioning.

Cross-cutting: cybersecurity plan, responsibilities, supplier interfaces, configuration/change management, continual monitoring and cybersecurity case. Revisit TARA when architecture, dependencies or threat assumptions change. Clause table is a revision aid, not a substitute for the normative standard.

## 5. TARA and Risk Treatment

TARA (Threat Analysis and Risk Assessment) derives risk-based cybersecurity goals and treatment decisions.

```mermaid
flowchart LR
 A[Assets and damage scenarios] --> B[Impact rating]
 A --> C[Threat scenarios and attack paths]
 C --> D[Attack feasibility]
 B --> E[Risk determination]
 D --> E
 E --> F[Risk treatment]
 F --> G[Goals or claims]
```

Impact categories include safety, financial, operational and privacy. Attack feasibility can use attack potential (elapsed time, expertise, knowledge, opportunity and equipment), CVSS-based or attack-vector-based methods as appropriate. Risk is determined using the selected documented method; do not assume a universal multiplication formula.

| Example step | Camera integrity |
|---|---|
| Asset | Authentic camera stream and configuration |
| Damage scenario | Misleading driver-assistance view |
| Threat scenario | Unauthorized modification or replay |
| Attack path | Compromised guest or exposed camera interface |
| Treatment | Reduce risk through access isolation, authenticated control and freshness where required |
| Goal | Prevent or detect unauthorized camera data/configuration modification |
| Evidence | Negative tests, isolation tests, latency and degraded-mode validation |

Treatment options: avoid, reduce, share or retain risk. Document rationale, residual risk and acceptance authority. TARA is distinct from HARA: attack feasibility is not ASIL exposure/controllability.

## 6. Cybersecurity Architecture and Work Products

Translate goals into measurable requirements and allocate to components with explicit interfaces and trust assumptions.

| Level | Example |
|---|---|
| Goal | Prevent unauthorized firmware execution |
| System requirement | ECU shall authenticate executable firmware before activation |
| Architecture | ROM trust anchor, signed boot stages, rollback protection |
| Software requirement | Boot verifier shall reject invalid signatures and disallowed versions |
| Verification | Corrupt signature, wrong key, rollback, interrupted update |
| Evidence | Test reports, configuration records, review findings |

Maintain bidirectional traceability from asset/threat/risk through goals, requirements, design, tests and residual risk. Document trust boundaries, key ownership, HSI, security states, failure behavior, resource budgets and supplier assumptions. A cybersecurity case is a structured argument supported by evidence that cybersecurity objectives are met; it is not merely a collection of test reports. Cybersecurity claims document justified assumptions or risk retention as applicable. Coordinate with safety case and release governance.

## 7. Cryptography Fundamentals

| Primitive | Purpose | Typical choice |
|---|---|---|
| Symmetric encryption | Confidentiality | AES |
| AEAD | Confidentiality + integrity/authenticity | AES-GCM, ChaCha20-Poly1305 |
| Hash | Fixed-size digest | SHA-256/384 |
| MAC | Shared-key message authentication | HMAC-SHA-256, AES-CMAC |
| Signature | Public-key authenticity/integrity | ECDSA, RSA-PSS |
| Key agreement | Establish shared secret | ECDH |
| KDF | Derive context-specific keys | HKDF |
| Randomness | Keys, nonces, challenges | Approved CSPRNG seeded with entropy |

Hashing is not encryption; a plain hash alone does not authenticate an attacker-controlled message. Signatures do not encrypt data. AES-GCM requires unique nonces per key; reuse can break security. Use vetted libraries, authenticated encryption, constant-time operations where appropriate and cryptographic agility. Avoid custom cryptography, ECB, obsolete hashes for security and hardcoded keys.

Hybrid protocols use asymmetric authentication/key agreement and symmetric bulk encryption. A 256-bit hash has approximately 128-bit generic collision resistance. Key size comparisons depend on algorithm, not just bit count.

## 8. PKI and Key Lifecycle Management

PKI establishes trust using certificates binding public keys to identities. A root CA signs intermediate CAs, which sign device/service certificates. Verify chain, trust anchor, validity, key usage, identity and revocation policy; a valid signature alone is insufficient.

| Lifecycle | Control |
|---|---|
| Generation | CSPRNG, HSM/TEE-backed keys where required |
| Provisioning | Authenticate device and factory, bind identity |
| Storage/use | Non-exportable private keys, purpose restrictions |
| Rotation | Overlap validity and support recovery |
| Revocation | CRL/OCSP or appropriate offline policy |
| Destruction | Zeroization or cryptographic erasure |

Separate development, production, update signing, diagnostics and TLS keys. Keep CA and signing private keys in controlled HSM infrastructure; devices generally store trust anchors and their own private keys. Mutual TLS authenticates both endpoints. Attestation supplies signed evidence about device identity/state to a verifier; freshness and trust policy are essential. Plan for disconnected vehicles, unreliable clocks and compromised signing keys.

## 9. Hardware Security and Root of Trust

A hardware root of trust is the initial trusted mechanism for verification, measurement or protected key operations.

| Mechanism | Role |
|---|---|
| Boot ROM | Immutable initial verification logic |
| eFuse / OTP | Trust-anchor digest, lifecycle configuration, counters where supported |
| HSM | Isolated cryptographic operations and protected key storage |
| TRNG | Entropy source for random generation |
| MPU/MMU | CPU access isolation |
| IOMMU/SMMU | DMA address translation and isolation |
| Debug controls | Restrict JTAG and privileged debug in production |

Trust anchors need not be secret; private signing keys must remain secret. Secure boot and hardware isolation solve different problems. SMMU does not authenticate firmware or encrypt memory. Configure stream IDs, translation contexts, mappings and permissions according to hardware design; deny unintended DMA access. Consider physical attacks, fault injection and side channels according to TARA. Production lifecycle transitions may be irreversible; validate provisioning before locking.

## 10. Secure Boot and Chain of Trust

Secure boot authenticates executable stages before transferring control. Measured boot records measurements for later appraisal; it does not necessarily block execution.

```mermaid
flowchart LR
 R[ROM trust anchor] -->|Verify| B[Boot firmware]
 B -->|Verify| L[OS loader]
 L -->|Verify| V[AVB vbmeta]
 V --> K[Kernel / boot images]
 V --> D[Verified partitions]
```

AVB uses signed vbmeta metadata, hash/hash-tree descriptors and optional chained partition metadata. Bootloader verifies the trusted key, signatures and rollback indices; dm-verity verifies protected filesystem blocks against authenticated hash-tree roots at runtime. Rollback protection requires trusted persistent version state and carefully coordinated update success handling. Locked and unlocked boot states have different policies.

Failure handling: reject untrusted images, select a verified recovery path or permitted alternate slot, report failure and preserve required safety behavior. Test wrong key, tampered metadata, corrupted blocks, rollback, power loss and recovery. Secure boot does not prevent all runtime exploits.

## 11. TrustZone, TEE and Secure Storage

ARM TrustZone separates Secure and Non-secure security states; exception levels and security state are distinct concepts. Typical A-profile systems use EL3 secure monitor, normal-world OS at NS-EL1 and trusted OS at S-EL1 (implementation varies). SMC calls enter monitor-mediated services.

```mermaid
flowchart LR
 A[Android client] --> B[HAL / TEE client]
 B --> C[Kernel TEE driver]
 C -->|SMC / transport| D[Secure monitor]
 D --> E[Trusted OS / TA]
 E --> F[Protected keys / RPMB]
```

TEE trusted applications implement restricted services such as cryptographic operations. OP-TEE and Qualcomm QTEE/QSEE are examples with different interfaces. Android KeyMint (successor to Keymaster) exposes hardware-backed key operations when supported; StrongBox is a distinct stronger hardware-backed implementation option. Gatekeeper verifies credentials; authentication tokens can gate key use.

RPMB (Replay Protected Memory Block) uses authenticated access and write counters to resist replay; it is not automatically confidential storage. Encryption and key management may be layered above it. Validate shared-memory bounds, caller authorization, TA updates and rollback policies. TEE isolation is not immunity from vulnerabilities.

## 12. Qualcomm Platform Security

Typical Qualcomm-based Android platforms have a hardware-authenticated boot chain beginning with PBL in ROM, followed by platform-specific boot firmware such as XBL and an Android loader such as ABL. Exact stages, partition names, signing policies and secure-world interfaces vary by SoC, BSP and OEM.

| Area | Engineering focus |
|---|---|
| PBL / XBL / ABL | Trust anchor, image authentication, boot policy |
| QTEE / QSEE | Trusted services, secure storage, KeyMint integration |
| Fuse provisioning | OEM root digest, lifecycle and debug configuration |
| SMMU / interconnect | DMA isolation, stream mapping, access protection |
| Subsystem firmware | Authentication, versioning and isolation of DSP/modem/other processors |
| Android AVB | vbmeta, rollback indices, locked boot state |

For SA8155/8255 multi-OS designs, establish which boot stages authenticate QNX host, hypervisor, Android guest and auxiliary firmware. Verify trust ownership across suppliers, update compatibility and recovery. Do not assume a smartphone boot sequence or QSEE API applies unchanged to automotive BSPs. Confirm implementation using authorized Qualcomm/OEM documentation, boot logs, partition manifest and security configuration.

<!-- QUALCOMM-DEEP-DIVE-START -->
### 12.1 Qualcomm Secure Boot Chain & ARM Exception Levels (SA6155 / SA8155 / SA8295)

| Layer / Stage | Execution Level | Memory / Trust Anchor | Key Security Responsibility |
|---|---|---|---|
| **PBL** (Primary Boot Loader) | EL3 (Secure ROM) | OCIMEM SRAM / Mask ROM | Immutable RoT; reads **QFPROM / OTP eFuse** (Root CA **SHA-256/384 hash**, anti-rollback version, debug disable fuses), verifies **XBL** |
| **XBL** (Extensible Boot Loader) | EL3 (Secure) | Early SRAM → trains LPDDR → DRAM | Initializes DDR/PMIC; verifies signed ELF chain (**Root CA → Attestation CA → SW_ID Leaf Cert** via SecTools 3-tier PKI) for **QTEE**, **QHEE**, and **TME** (SA8295) |
| **QTEE / TrustZone** | **EL3** (Monitor) + **S-EL1** (TA OS) | Isolated Secure RAM (TZ carve-out) | Derives **HUK** (Hardware Unique Key), hosts **KeyMint**, **Widevine TA**, and **RPMB** access via **SMC** calls |
| **QHEE** (Qualcomm Hypervisor) | **EL2** | Hypervisor-owned RAM | Owns **Stage-2 SMMU/IOMMU** page tables, static CPU/RAM partitioning, **vGIC**, and **VirtIO** isolation between QNX and Android |
| **ABL** (Android Boot Loader) | **EL1** (Non-Secure) | DRAM | Launched by QHEE; performs **AVB (Android Verified Boot)** using `vbmeta` + RPMB anti-rollback index before booting Android kernel |
| **QNX / Android Kernel** | **EL1** (Non-Secure) | Partitioned Guest DRAM | Enforces SELinux/POSIX, cgroups, and talks to QTEE only through controlled SMC/TEE drivers |
| **Apps / Daemons / CDM** | **EL0** (Non-Secure) | Virtualized User Space | Least-privilege execution; no direct physical access to secure RAM, keys, or decrypted media buffers |

> *Note:* ARMv8/v9 defines **EL0–EL3** (there is no EL4). On SA8295, **TME** (Trust Management Engine) acts as a dedicated hardware Root-of-Trust subsystem alongside the SoC secure boot chain.

**Boot-time vs. Runtime Separation**
* **SecTools / QFPROM eFuse** protects firmware authenticity at boot (Root of Trust).
* **AUTOSAR SecOC** (on VIP/CAN) protects runtime vehicle messages—distinct from SoC signing tools.
* **RPMB** (Replay Protected Memory Block) in eMMC/UFS stores anti-rollback counters and KeyMint/AVB state, accessible only via authenticated TrustZone/SMC requests.

**Implementation qualifications (important for interviews):** The table is an illustrative platform model, not a verified boot manifest for these three SoCs. Exact PBL/XBL execution levels, certificate hierarchy (commonly root, attestation CA and attestation certificate, with SW_ID as signing metadata), hash algorithms, fuse fields, image authentication order and TME responsibilities depend on the BSP and signing profile. HUK is hardware-rooted; secure services may derive purpose-specific keys from it. ABL need not be launched by QHEE or execute at EL1. QNX Hypervisor and Qualcomm QHEE are not interchangeable names; establish the actual EL2 owner and whether QNX is host or guest. SELinux and cgroups are Linux/Android mechanisms; QNX uses its own process abilities, security policies and resource controls. RPMB is authenticated replay-protected storage, not intrinsically TrustZone-only; normal-world drivers may relay requests. AVB rollback indices and KeyMint state need not use RPMB on every implementation. SecTools is signing/provisioning tooling, not the runtime verifier.

---

### 12.2 SMMU / IOMMU, DMA & Secure RAM Isolation

To maintain both **Security** and **ISO 26262 Freedom from Interference (FFI)** across QNX (Cluster/RVC) and Android (IVI):

* **Carved-out Secure RAM:** Physical DRAM regions allocated to QTEE, DRM/SVP (Secure Video Path), and safety-critical display/camera pipelines are locked via hardware firewalls (XPU/DDR access control). Non-secure EL1/EL0 masters cannot map or read these pages.
* **SMMU (System MMU / IOMMU) & Stream IDs:** Every DMA-capable master (GPU, VPU/Video Decoder, Camera/AIS, Display, USB, Ethernet) is assigned a unique **Stream ID**.
* **Hypervisor-owned Stage-2 Translation:** QHEE configures Stage-2 SMMU tables and Device Tree mappings so a compromised guest OS or peripheral DMA engine can only access its explicitly assigned carve-out ring buffers—never another guest's memory or Secure RAM.
* **Fault Isolation:** Unauthorized DMA triggers an SMMU context fault trapped by QHEE/QTEE without corrupting QNX telltales, chimes, or reverse-camera overlays.

**Implementation qualifications:** Secure video, safety-related and ordinary guest carve-outs are distinct concepts; not every safety buffer is TrustZone-secure. Stream IDs identify DMA traffic contexts; masters may have multiple IDs, share IDs or bypass an SMMU depending on hardware. Device Tree describes hardware and reserved regions but does not enforce isolation. CPU stage-2 translation and SMMU stage-2 translation are separate mechanisms; ownership may reside with the hypervisor, trusted host or secure firmware. DMA buffers can be dynamically mapped, not just fixed ring buffers. Fault routing and containment are platform-specific; FFI requires evidence covering memory, timing, bandwidth, interrupts and recovery, not just SMMU configuration.

| Implementation layer | Responsibility |
|---|---|
| Device Tree / platform manifest | Describe reserved-memory, IOMMU stream IDs and device ownership |
| Host / hypervisor / secure firmware | Establish trusted mappings, access permissions and firewall policy |
| Device driver | Allocate or import DMA buffers, map with DMA API, program device IOVA, unmap after completion |
| SMMU / interconnect | Translate and enforce DMA access; report violations |
| Verification | Exercise unauthorized DMA, stale mappings, guest restart and resource contention |

---

### 12.3 End-to-End Secure Multimedia Pipeline (Netflix / YouTube → Widevine L1 → HDCP)

For protected 1080p/4K streaming, decrypted video frames **never touch normal Android RAM (EL0/EL1)**.

```text
[CDN (Encrypted CMAF/MP4 + CENC)]
        │  TLS (HTTPS)
        ▼
[App / Media3 (EL0)] ──► [MediaCodec / Clear metadata]
        │  License Request (OEMCrypto / Widevine CDM)
        ▼
[License Server] ──► Encrypted Content Keys (CEK)
        │  SMC (Secure Monitor Call)
        ▼
[Widevine TA in QTEE / TrustZone (S-EL1 / EL3)]
        │  Unwraps CEK in Secure RAM (bound to HUK / Device Cert)
        ▼
[Secure Hardware Video Decoder (VPU)]
        │  Decrypts & decodes into SMMU-protected SVP Secure Buffers
        ▼
[Display Processing / DPU (QNX Screen / Composer)]
        │  Direct secure plane scan-out (no CPU/GPU readback)
        ▼
[HDCP 2.2 / 2.3 Tx] ──► Encrypted HDMI / DP / GMSL / Display Panel
```

**Implementation qualifications:** This is a conceptual protected playback path. License traffic returns through the client/CDM; the server does not issue SMC calls. Encrypted media delivery and license acquisition are separate paths. Key unwrapping, device binding and decrypt/decode placement depend on OEMCrypto and hardware implementation. Widevine L1 requires protected processing of protected content; resolution entitlement depends on service certification and license policy, and ordinary YouTube playback does not necessarily use Widevine. Protected buffers may reside in DRAM inaccessible to normal-world CPU mappings; approved protected GPU composition may be supported. HDCP protects supported external digital links (e.g. HDMI/DP) when required by policy; internal panels and GMSL links do not automatically use HDCP. QNX Screen involvement depends on display ownership and the certified protected path.

**Android integration:** MediaDrm/CDM handles license sessions; MediaCrypto and MediaCodec secure decoding connect encrypted samples to the protected pipeline. Protected gralloc allocations and HWC/Composer enforce supported display paths. Verify secure decoder selection, protected buffer handling, screenshot/readback restrictions, output protection policy and failure behavior on untrusted displays. Do not assume that Widevine L1 alone guarantees a particular resolution or display topology.

<!-- QUALCOMM-DEEP-DIVE-END -->

## 13. Linux and Android Security

| Layer | Mechanism |
|---|---|
| Linux identity | UID/GID, DAC, capabilities |
| Mandatory policy | SELinux/LSM domains and object labels |
| Process restriction | seccomp, namespaces, cgroups (resource control) |
| Android apps | Per-app UID, permissions, sandbox |
| IPC | Binder caller identity, service permissions, SELinux rules |
| Integrity | AVB, dm-verity, fs-verity; Linux IMA/EVM where configured |
| Data protection | File-based encryption (DE/CE), KeyMint-backed keys |

SELinux policy example (illustrative): `allow camera_service camera_device:chr_file { open read ioctl };` grants only the listed operations to the named types; actual policy requires appropriate labels, ioctl restrictions and review of neverallow rules. Diagnose AVC denials using source/target context, class and permission; do not blindly use audit2allow or switch to permissive.

Binder services must authorize the actual caller before privileged operations and validate all untrusted inputs. Android permissions alone do not replace native service checks. Separate vendor/system policy and respect Treble boundaries. Linux capabilities split root privileges; seccomp limits syscalls, not file access. Test policy enforcement and least privilege in production builds.

## 14. Hypervisor and Multi-OS Security

A hypervisor isolates guest CPU, memory and devices; the host, hypervisor and shared backends are part of the trusted computing base.

| Boundary | Controls |
|---|---|
| CPU | Guest privilege separation, scheduling quotas |
| Memory | Stage-2 translation, explicit shared regions |
| DMA | IOMMU mappings and device ownership |
| Virtual devices | Validate descriptors, bounds, lengths and state |
| IPC | Authenticate endpoints, authorize operations, rate limit |
| Host | QNX process abilities/security policies, minimal services |

In a QNX-host/Android-guest cockpit, assume the guest may be compromised. Restrict access to cluster/display resources, camera buffers and vehicle signals. Validate shared-memory ownership, synchronization and lifetime; prevent stale mappings and unintended cross-guest reads. Use bandwidth and CPU budgets to protect availability. Verify isolation under malformed requests and guest restart. Virtualization is not automatically a safety or security certification; evidence depends on configuration and integration.

## 15. Vehicle Network Security

CAN traditionally lacks built-in sender authentication and confidentiality. A CAN identifier denotes message priority/type, not authenticated sender identity. CAN FD increases payload capacity but does not inherently add security.

| Technology | Protection |
|---|---|
| AUTOSAR SecOC | Message authenticity/integrity and freshness |
| Gateway | Segmentation, allowlists, direction/rate policy |
| MACsec | Ethernet link-layer protection |
| TLS / DTLS | Transport/application channel protection |
| IDS | Detect anomalous traffic; response must consider safety |

SecOC combines authentic I-PDU data with an authenticator and freshness information according to configuration. Truncated MACs trade bandwidth against forgery resistance; freshness synchronization and key management are critical. SecOC does not normally encrypt payloads. Ethernet VLANs alone are not authentication. Protect SOME/IP and other service interfaces with endpoint authorization and input validation. Account for latency, bus load, startup synchronization and degraded operation.

## 16. Diagnostics and UDS Security

UDS (ISO 14229) defines diagnostic services; DoIP (ISO 13400) transports diagnostics over IP. Transport connectivity does not imply authorization.

| Service | Security relevance |
|---|---|
| 0x10 DiagnosticSessionControl | Restrict available functions by session |
| 0x27 SecurityAccess | Challenge/response access control |
| 0x29 Authentication | Authentication mechanisms per supported profile |
| 0x34 / 0x36 / 0x37 | Download, transfer and transfer exit |
| 0x31 RoutineControl | Authorize sensitive routines |
| 0x2E WriteDataByIdentifier | Protect configuration writes |

Use authenticated testers, role-based service permissions, freshness, rate limits and session timeout. Validate vehicle state before dangerous operations. Protect diagnostic secrets and avoid fleet-wide static credentials. Secure flashing additionally requires signed images, compatibility checks, rollback policy and safe recovery. Log privileged operations without exposing keys. Test unauthorized roles, invalid sessions, expired credentials and interrupted flashing in an authorized lab.

## 17. Connectivity and External Interface Security

Treat all external data as untrusted even after pairing or network authentication.

| Interface | Controls |
|---|---|
| Wi-Fi | WPA2/WPA3 as applicable, secure configuration, network segmentation |
| Bluetooth | Appropriate authenticated pairing, profile restrictions, updates |
| USB | Restrict functions, validate descriptors/media, disable unnecessary debug |
| Cellular/cloud | TLS, endpoint identity, token scope, certificate lifecycle |
| Phone projection | Isolate projection services, validate protocol inputs |
| Media/camera | Sandboxed parsers, bounds checks, buffer ownership |

Minimize listening services, default credentials and unnecessary permissions. Separate passenger networks from vehicle-critical networks. Pairing is not authorization for every vehicle operation. Protect personal data and clear user-specific state on ownership transfer. Use negative testing, protocol fuzzing and dependency monitoring.

## 18. Secure OTA and Software Updates

Secure updates require authenticity, integrity, compatibility, anti-rollback, availability and auditable release governance.

```mermaid
flowchart LR
 A[Build and sign] --> B[Publish signed metadata]
 B --> C[Download and verify]
 C --> D[Install inactive slot]
 D --> E[Verified boot and health check]
 E --> F[Commit successful version]
 E -->|Failure| G[Permitted recovery]
```

Android A/B updates install to an inactive slot; Virtual A/B uses snapshots on supported systems. Boot success and rollback-index handling must be coordinated with platform policy. TLS protects transport but signed artifacts protect against compromised distribution infrastructure. Uptane/TUF-style metadata can provide role separation, expiry and protection against rollback/freeze attacks subject to trusted time and configuration.

For multi-ECU/multi-OS updates, define dependency manifests, sequencing, power conditions, compatibility, failure recovery and vehicle-state constraints. Maintain software version records and SUMS evidence. Test interrupted download/install, invalid signatures, insufficient space, incompatible dependencies and recovery.

## 19. Manufacturing and Provisioning Security

Factory security bridges product design and production operations.

| Stage | Controls |
|---|---|
| Station enrollment | Authenticate stations, operators and tooling |
| Initial flashing | Approved signed images, traceable versions |
| Device identity | Unique keys/certificates, bind serial and ECU identity |
| Provisioning | HSM-backed authorization, protected transport, audit |
| Lifecycle transition | Validate fuses, boot policy, debug restrictions |
| End-of-line | Verify identity, secure boot and production configuration |
| Rework/RMA | Authorized recovery, revocation, controlled debug |

Prefer on-device key generation when supported; never log private keys or distribute production signing keys to stations. Separate development and production credentials. Design idempotent provisioning and recovery for interrupted operations; irreversible fuse programming requires strict prechecks and authorization. Maintain chain of custody and production evidence without retaining unnecessary secrets.

## 20. Secure Software Development and SBOM

Integrate security into requirements, design, implementation, CI and release.

| Technique | Purpose |
|---|---|
| Secure coding/review | Prevent memory, concurrency and authorization defects |
| SAST | Analyze source without executing it |
| DAST | Exercise running interfaces |
| SCA | Identify dependencies and known vulnerabilities |
| Fuzzing | Explore malformed and unexpected inputs |
| SBOM | Inventory components and versions |
| VEX | Communicate vulnerability applicability/status |

Use MISRA/CERT guidance as appropriate, bounds-safe APIs, checked arithmetic, RAII and clear ownership. Enable compiler warnings, stack protection, ASLR/PIE and relevant sanitizers in test builds. SBOM formats include SPDX and CycloneDX; capture transitive dependencies, firmware and supplier components where possible. SBOM is not proof of security. Protect CI credentials, pin dependencies, sign artifacts and record provenance. Triage findings based on exposure and product risk rather than scanner severity alone.

## 21. Cybersecurity Verification and Validation

Verification checks requirements; validation checks cybersecurity goals in the intended operational context.

| Method | Example |
|---|---|
| Review | Trust boundaries, key ownership, least privilege |
| Unit/integration | Signature verification, authorization, error paths |
| Negative tests | Invalid certificates, replay, malformed input |
| Fuzzing | Diagnostic, IPC and media parsers in isolated lab |
| Penetration testing | Authorized assessment of realistic attack paths |
| Fault/recovery | Power interruption, guest restart, update failure |
| Resource testing | CPU, memory, bus and latency under hostile load |

Define scope, preconditions, expected result, test environment, pass/fail criteria and evidence. Use representative production configurations and verify fixes through regression. Example: attempt to access a host-only camera buffer from an unauthorized guest; expect denial, no disclosure and no disruption of required functions. Security testing cannot prove absence of vulnerabilities. Record residual limitations and coordinate release decisions with safety and product teams.

## 22. Vulnerability Management and Incident Response

Continual monitoring covers supplier advisories, CVEs, SBOM matches, field telemetry and coordinated vulnerability disclosure.

| Step | Action |
|---|---|
| Identify | Intake, component/version matching |
| Assess | Reachability, exploitability, impact, affected fleet |
| Prioritize | Product risk, safety implications, active exploitation |
| Respond | Containment, mitigation, patch, supplier coordination |
| Deploy | Validated update and controlled rollout |
| Close | Verify remediation, record residual risk, lessons learned |

CVSS describes technical severity; it is not a complete automotive risk assessment. VEX can document whether a product is affected and why. VSOC monitoring should use privacy-conscious telemetry, authenticated logs and actionable alerts. Incident plans define roles, escalation, evidence preservation, communication and applicable regulatory reporting. Track time to triage/remediate, affected fleet and patch adoption. Reassess TARA when new threats invalidate assumptions.

## 23. Post-Production and Decommissioning

Post-production activities continue for the agreed cybersecurity support period: monitor vulnerabilities, maintain certificates, support updates and coordinate suppliers. Plan end-of-support before launch, including communication to OEM/users and residual risk assessment.

Decommissioning or ownership transfer should revoke obsolete credentials, remove user data, unlink cloud accounts and securely erase protected data where feasible. Cryptographic erasure requires reliable destruction of all relevant keys and copies. Distinguish factory reset, ownership transfer, RMA and permanent retirement; each has different retention and recovery requirements. Ensure retirement actions do not compromise required safety or lawful retention. Document unsupported components and migration paths.

## 24. Architecture Trade-offs and Case Studies

### Case A — Multi-OS cockpit camera
Threat: compromised IVI guest accesses or modifies camera/cluster resources. Design: host-owned safety-relevant resources, restricted virtual interfaces, SMMU mappings, explicit buffer ownership, authenticated control where needed and bounded resource usage. Trade-off: copying buffers improves isolation but increases bandwidth/latency; controlled zero-copy reduces cost but requires stronger ownership and mapping discipline. Verify unauthorized access, restart and overload behavior.

### Case B — Secure OTA across host and guest
Threat: valid but incompatible software versions or rollback. Design: signed compatibility manifest, coordinated activation, verified recovery and version policy. Trade-off: atomic multi-component updates increase storage and orchestration complexity but reduce mixed-version risk.

### Case C — Factory provisioning
Threat: compromised station or leaked fleet credential. Design: unique device identities, authenticated stations, HSM-controlled authorization, audit and controlled lifecycle transition. Trade-off: provisioning latency and infrastructure cost versus fleet-wide compromise exposure.

Use a decision matrix with weighted security risk reduction, safety, performance, BOM, integration effort and lifecycle support. Mandatory requirements are hard constraints, not tradeable scores. Document assumptions, alternatives, evidence and residual risk.

## 25. Interview Questions and Answers

| Question | Concise answer |
|---|---|
| Secure boot vs measured boot? | Secure boot enforces authorization; measured boot records evidence for appraisal. |
| AVB vs dm-verity? | AVB authenticates metadata/images; dm-verity verifies protected blocks at runtime. |
| Why RPMB? | Authenticated replay-resistant persistent storage; confidentiality needs separate protection. |
| TrustZone vs hypervisor? | Security-state separation versus virtual machine isolation; complementary mechanisms. |
| Why SMMU? | Restricts DMA to authorized mappings independently of CPU page tables. |
| Hash vs MAC vs signature? | Digest, shared-key authentication, public-key authentication respectively. |
| Why not TLS alone for OTA? | Signed artifacts remain verifiable independently of transport/distribution trust. |
| SecOC vs encryption? | SecOC authenticates messages and freshness; does not generally encrypt them. |
| TARA vs HARA? | Security risk from threats/attack feasibility versus functional safety hazards and ASIL classification. |
| R155 vs R156? | Cybersecurity management/type approval versus software update management/type approval. |
| How handle a critical supplier CVE? | Assess applicability, exposure and vehicle impact; agree mitigation, validate and track rollout. |
| How prove guest isolation? | Review mappings/interfaces and test unauthorized access, malformed requests and resource exhaustion. |

For leadership interviews, explain context, risk, alternatives, decision criteria, cross-team alignment, verification evidence and outcome. Use real project evidence without disclosing confidential details or inventing metrics.

## 26. Quick Revision

| Remember | Key distinction |
|---|---|
| CIA + authenticity + freshness | Security properties |
| TARA | Asset → damage/threat → impact/feasibility → risk → treatment |
| ISO 21434 / R155 / R156 | Engineering / cybersecurity regulation / update regulation |
| Root of trust → verified boot | Establish initial execution trust |
| TEE / HSM / RPMB | Isolated execution / protected crypto / replay-resistant storage |
| SELinux / seccomp / SMMU | Object access / syscall restriction / DMA isolation |
| SecOC / TLS / MACsec | Message / channel / link protection |
| PKI | Identity, trust chain, lifecycle |
| OTA | Signed artifacts, compatibility, recovery, rollback policy |
| SBOM / VEX / CVE | Inventory / applicability / vulnerability identifier |

**Architecture review checklist:** assets and boundaries; TARA and goals; requirements allocation; keys and provisioning; boot and runtime isolation; external interfaces; updates and recovery; safety interaction; verification evidence; supplier responsibilities; field monitoring; end-of-support.

**Interview pattern:** define → explain mechanism → show implementation boundary → discuss failure modes → verify → state trade-offs.

## 27. References

Use the normative editions and applicable OEM/supplier requirements for compliance decisions. Public documentation starting points (links not live-verified in this revision):

- [ISO/SAE 21434:2021](https://www.iso.org/standard/70918.html)
- [ISO 24089:2023](https://www.iso.org/standard/77796.html)
- [UNECE vehicle regulations](https://unece.org/transport/vehicle-regulations) — UN R155/R156.
- [Android security documentation](https://source.android.com/docs/security) — AVB, KeyMint, SELinux, encryption.
- [Android Verified Boot source and documentation](https://android.googlesource.com/platform/external/avb/)
- [Linux kernel security documentation](https://docs.kernel.org/security/)
- [Arm developer documentation](https://developer.arm.com/documentation) — TrustZone, exception levels, SMMU.
- [OP-TEE documentation](https://optee.readthedocs.io/)
- [AUTOSAR standards](https://www.autosar.org/standards) — SecOC and crypto stack.
- [Uptane standard](https://uptane.org/)
- [NIST cryptographic standards](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines)
- [SPDX](https://spdx.dev/) and [CycloneDX](https://cyclonedx.org/)
- [FIRST CVSS](https://www.first.org/cvss/) and [NVD](https://nvd.nist.gov/)
- [QNX documentation](https://www.qnx.com/developers/docs/)
- Qualcomm platform-specific security: authorized SoC/BSP documentation and OEM security requirements; do not infer proprietary implementation from generic Android examples.


