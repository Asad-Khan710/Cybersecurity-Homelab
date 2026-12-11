# Cybersecurity Homelab

A dedicated infrastructure platform for hands-on enterprise IT and cybersecurity projects. This repository documents the shared homelab itself: hardware, Proxmox deployment, host configuration and hardening, network architecture, monitoring, dashboards, maintenance, backups and future expansion. The lab starts with a Dell OptiPlex 7070 Micro.

Individual hands-on projects will have their own repositories, with focused objectives, configurations, testing evidence and lessons learned. They will reference this infrastructure baseline rather than duplicate its setup.

## Documentation

- [Homelab Activity Log](LOG.md) — chronological record of completed work, tests and troubleshooting

- [Hardware Selection and Validation](Hardware%20and%20Planning/HardwareAndPlanning.md)
- [BIOS Configuration and Evidence](Hardware%20and%20Planning/BIOS-Configuration.md)
- [Proxmox Installation Media](Proxmox%20Installation/Installation-Media.md)
- [Proxmox Installation Configuration](Proxmox%20Installation/Installation-Configuration.md)
- [Management Network Troubleshooting](Proxmox%20Installation/Network-Troubleshooting.md)
- [Phase 1 Checkpoint](Proxmox%20Installation/Phase-1-Checkpoint.md)

## Project portfolio

The following are planned standalone projects hosted on this infrastructure. Repository links will be added when the projects are started and have meaningful content.

| Planned project | Focus |
| --- | --- |
| IT Service Desk Lab | Ticket lifecycle, troubleshooting, escalation, service requests and knowledge base |
| Active Directory Lab | Domain services, user and group management, Group Policy and access control |
| Home SOC Lab | SIEM, log collection, detection rules, alert triage and incident investigation |
| Vulnerability Management Lab | Authorized scanning, remediation, patch validation and reporting |
| Penetration Testing Lab | Isolated, authorized security testing and remediation verification |
| Self-Hosted Services Lab | Application deployment, access controls, monitoring and service validation |

Shared host configuration, network isolation, infrastructure monitoring, dashboard customization and platform maintenance remain in this repository. Project-specific deployments, experiments and results belong in their respective project repositories.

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
