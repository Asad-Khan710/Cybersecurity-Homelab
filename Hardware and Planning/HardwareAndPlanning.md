# Hardware Selection and Validation

## Overview

I am building a dedicated cybersecurity and IT infrastructure homelab to gain hands-on experience with virtualization, system administration, networking and security monitoring. I chose a compact enterprise desktop because I wanted a dedicated system that could be upgraded and eventually joined to a multi-node cluster.

## Hardware

| Component | Specification |
|---|---|
| System | Dell OptiPlex 7070 Micro |
| Processor | Intel Core i7 (exact model not yet recorded) |
| Memory | 16 GB DDR4 |
| Storage | 500 GB SSD |
| Hypervisor | Proxmox VE (planned) |
| Future memory upgrade | 32 GB if needed |

## Hardware validation

Before replacing the existing Windows installation, I performed hardware checks and ran Dell's built-in diagnostics. All diagnostics passed, according to my testing. I also checked the SSD using CrystalDiskInfo and recorded 92% health (self-reported from initial testing; screenshot not currently available). Detailed diagnostic screenshots and temperature readings have not been supplied.

## Design considerations

I plan to start with 16 GB of memory and upgrade only when resource usage requires it. The lab will use wired Ethernet for management. Intentionally vulnerable systems will be isolated from my personal network before security testing begins. In the future, I plan to add nodes to explore clustering, migration and infrastructure resilience.

## Project status

- Hardware acquisition: complete.
- Hardware diagnostics: passed.
- BIOS settings: photographed; final save and boot verification pending.
- Proxmox installation: planned.
- Network isolation: planned.

See [BIOS Configuration](BIOS-Configuration.md) for the firmware settings and photographic evidence.
