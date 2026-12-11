# Cybersecurity Homelab

A dedicated learning environment for virtualization, enterprise IT infrastructure and cybersecurity. The project starts with a Dell OptiPlex 7070 Micro and will expand as resource requirements grow.

## Documentation

- [Homelab Activity Log](LOG.md) — chronological record of completed work, tests and troubleshooting

- [Hardware Selection and Validation](Hardware%20and%20Planning/HardwareAndPlanning.md)
- [BIOS Configuration and Evidence](Hardware%20and%20Planning/BIOS-Configuration.md)
- [Proxmox Installation Media](Proxmox%20Installation/Installation-Media.md)
- [Proxmox Installation Configuration](Proxmox%20Installation/Installation-Configuration.md)
- [Management Network Troubleshooting](Proxmox%20Installation/Network-Troubleshooting.md)
- [Phase 1 Checkpoint](Proxmox%20Installation/Phase-1-Checkpoint.md)

## Current status

**Phase 1 — Installation and remote access: complete.**

| Baseline | Observed value |
| --- | --- |
| Hypervisor | Proxmox VE 9.3.1 |
| Nodes | 1 standalone node, online |
| Logical CPUs | 8 |
| Memory visible to host | 15.40 GiB |
| Aggregate configured storage | 441.83 GiB |
| Guests | 0 VMs, 0 containers |

**Next phase:** Hardware and storage validation, repository troubleshooting, system updates and security hardening. No guest workloads or network isolation have been deployed.


Hardware acquired and diagnostics passed. BIOS settings photographed. On December 10, 2026, the Proxmox VE 9.3-1 ISO SHA-256 checksum was verified and a 16 GB installation USB was written using Rufus in DD mode. The Dell successfully booted the Proxmox installer in UEFI mode with Secure Boot enabled. Storage, system and management network settings have been selected. Proxmox has been installed and reached the local console login prompt. The static management address is outside the router's DHCP pool. Initial network connectivity was restored by connecting Ethernet; ICMP and TCP port 8006 tests passed. Remote web login to Proxmox VE 9.3.1 succeeded. Hardware and storage verification, updates and hardening are next. Network isolation, virtual machines and future clustering are not yet implemented.
