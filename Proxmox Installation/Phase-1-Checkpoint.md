# Phase 1 — Installation baseline and handoff

**Date:** December 10, 2026  
**Status:** Installation and remote access complete. Hardening pending.

## Completed

- Validated hardware and prepared UEFI firmware with Secure Boot enabled.
- Verified the installation ISO with SHA-256 and created USB installation media in DD mode.
- Installed Proxmox VE with ext4 and LVM-thin storage on the dedicated NVMe SSD, replacing Windows.
- Configured a static management address outside the router's dynamic DHCP pool.
- Resolved a disconnected Ethernet link and verified ICMP, TCP port 8006 and remote web authentication.

## Initial Datacenter Summary

| Metric | Observed value |
| --- | --- |
| Proxmox version | 9.3.1 |
| Node health | Standalone node, online |
| Nodes | 1 online, 0 offline |
| Logical CPUs | 8 |
| CPU utilization | 0% (rounded display) |
| Memory | 1.77 GiB used / 15.40 GiB total (12% displayed) |
| Aggregate configured storage | 4.22 GiB used / 441.83 GiB total (1% displayed) |
| Virtual machines | 0 running, 0 stopped |
| LXC containers | 0 running, 0 stopped |
| Subscription | None |
| Uptime | 11 minutes, 7 seconds at capture |

These are initial dashboard observations, not performance benchmarks. The Datacenter Summary does not establish the exact processor model, physical core count, kernel version or actual individual storage pool sizes. These will be verified using the node Summary and read-only shell commands.

![Initial Datacenter Summary](screenshots/22-proxmox-datacenter-summary.webp)

*Initial resource and node health baseline following successful installation.*

## Open issues and next phase

1. Capture node Summary and verify CPU, RAM, storage, firmware and boot configuration.
2. Inspect the failed package database update task and verify gateway, DNS and repository configuration. The cause is not yet confirmed.
3. Configure appropriate official update repositories for a non-subscribed lab, then apply updates and validate the running version.
4. Verify time synchronization, SSH access policy and TLS certificate trust.
5. Establish dedicated administrator access, role-based permissions, MFA and recovery procedures.
6. Review host firewall and router exposure, including UPnP, without disrupting household devices.
7. Implement and test isolated lab networking before deploying vulnerable workloads.
8. Configure and test backups separately.

## Safe pause

The host is reachable from the shared home LAN and has not yet been hardened. I will avoid leaving the initial deployment running unattended until the exposure and update checks are complete. Graceful shutdown is available from the node toolbar or through `shutdown -h now`. The actual shutdown is not recorded as completed until confirmed.

## Screenshot notes

The login, dashboard and Datacenter Summary captures are included in the [installation screenshot index](screenshots/README.md), with identifying network information omitted.



See [Installation Configuration](Installation-Configuration.md#8-first-remote-web-login) for the login and first dashboard evidence.

## Documentation

- [Installation media](Installation-Media.md)
- [Installation configuration and decisions](Installation-Configuration.md)
- [Network troubleshooting](Network-Troubleshooting.md)
