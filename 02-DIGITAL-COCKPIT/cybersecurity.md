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

**Scope:** CIA, authenticity, accountability, defense in depth, least privilege.

## 2. Automotive Threat Model and Attack Surface

**Scope:** Assets, trust boundaries, attack paths, physical and remote interfaces.

## 3. Standards and Regulatory Compliance

**Scope:** ISO/SAE 21434, UN R155/R156, CSMS, SUMS.

## 4. ISO/SAE 21434 Engineering Lifecycle

**Scope:** Concept, development, production, operations, maintenance and end of support.

## 5. TARA and Risk Treatment

**Scope:** Damage scenarios, threat scenarios, impact, attack feasibility, risk treatment.

## 6. Cybersecurity Architecture and Work Products

**Scope:** Goals, claims, requirements, allocation, traceability, cybersecurity case.

## 7. Cryptography Fundamentals

**Scope:** AES, RSA, ECC, SHA, HMAC, AEAD, randomness.

## 8. PKI and Key Lifecycle Management

**Scope:** X.509, provisioning, rotation, revocation, attestation.

## 9. Hardware Security and Root of Trust

**Scope:** HSM, ROM, eFuse/OTP, TRNG, debug protection, SMMU.

## 10. Secure Boot and Chain of Trust

**Scope:** Signature verification, AVB, dm-verity, rollback protection.

## 11. TrustZone, TEE and Secure Storage

**Scope:** SMC, secure monitor, QTEE, OP-TEE, RPMB.

## 12. Qualcomm Platform Security

**Scope:** PBL, XBL, ABL, QSEE/QTEE, fuse provisioning; platform-specific variations.

## 13. Linux and Android Security

**Scope:** SELinux, DAC/MAC, seccomp, capabilities, Binder, KeyMint, FBE, IMA/EVM.

## 14. Hypervisor and Multi-OS Security

**Scope:** Isolation, shared memory, IPC, IOMMU, QNX security policies.

## 15. Vehicle Network Security

**Scope:** CAN, SecOC, Ethernet, MACsec, TLS, gateways, IDS.

## 16. Diagnostics and UDS Security

**Scope:** UDS 0x27/0x29, DoIP, authorization, secure flashing.

## 17. Connectivity and External Interface Security

**Scope:** Wi-Fi, Bluetooth, USB, cloud interfaces, authentication.

## 18. Secure OTA and Software Updates

**Scope:** Signed manifests, A/B updates, rollback protection, recovery.

## 19. Manufacturing and Provisioning Security

**Scope:** Device identity, certificate injection, secure flashing, debug locking.

## 20. Secure Software Development and SBOM

**Scope:** Secure coding, SAST, DAST, SCA, dependency management.

## 21. Cybersecurity Verification and Validation

**Scope:** Requirements verification, penetration testing, fuzzing, negative tests.

## 22. Vulnerability Management and Incident Response

**Scope:** CVE triage, monitoring, VSOC, coordinated disclosure, remediation.

## 23. Post-Production and Decommissioning

**Scope:** Field updates, key revocation, data erasure, end-of-support.

## 24. Architecture Trade-offs and Case Studies

**Scope:** Performance, cost, safety interactions, multi-OS cockpit examples.

## 25. Interview Questions and Answers

**Scope:** Architecture, implementation and leadership scenarios.

## 26. Quick Revision

**Scope:** Key concepts, checklists and comparisons.

## 27. References

**Scope:** Authoritative standards and platform documentation.

<!-- Revision outline: expand with implementation examples, trade-offs and verified references. -->
