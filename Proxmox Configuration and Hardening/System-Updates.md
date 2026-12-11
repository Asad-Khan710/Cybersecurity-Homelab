# System Updates

**Date:** December 11, 2026  
**Status:** Proposed upgrade reviewed from simulation summary; execution pending.

## Objective

Apply current Debian and Proxmox updates after fixing repository authorization, with a recorded pre-change baseline and post-change validation. See [Package Repository Configuration](Package-Repository-Configuration.md).

## 1. Simulate the upgrade

```bash
apt-get -s dist-upgrade
```

**Name:** Advanced Package Tool command-line utility (apt-get).  
**Arguments:** `-s` simulates operations without installing, configuring or removing packages. `dist-upgrade` resolves upgrades including dependency changes that may require new packages or removals. It is not by itself a distribution release migration.  
**Purpose:** Review the proposed transaction before permitting package changes.  
**Impact:** Simulation; no package changes.  
**Reason:** Detect unintended removals, dependency conflicts and kernel changes. Proxmox documents apt-get dist-upgrade for routine system updates; simulation provides an additional review step. Ordinary apt-get upgrade is more restrictive about dependency changes.

| Simulation summary | Observed |
| --- | ---: |
| Upgraded | 43 |
| Newly installed | 1 |
| To remove | 0 |
| Not upgraded | 0 |

New package: `proxmox-kernel-7.0.14-33-pve-signed`. Previously running kernel: `7.0.14-30-pve`. The visible package list includes libc6, libc-bin, OpenSSL, libssl3t64, pve-firmware, Proxmox access-control and cluster libraries, container services and backup tools. The visible libc6 and libc-bin transactions show Debian Security as the source. Not every upgrade is necessarily a security fix.

`Inst` describes a simulated package installation or upgrade and `Conf` describes simulated configuration. No removal is proposed in the displayed summary. The screenshot ends partway through the detailed transaction list; full completion is not visible.

## 2. Planned execution and checks

Confirm simulation completion and review the actual interactive transaction before accepting it. Ensure reliable power, local console access and a protected recovery copy of important configuration before making changes. No guest workloads have been created.

After successful upgrades, verify package status, reboot into the updated kernel, verify Secure Boot and remote management, and reassess the CPU mitigation status. Firmware and CPU microcode are separate from the kernel package; do not assume the unresolved CPU finding is fixed.

## Evidence

Simulation screenshot captured; upload pending.

## References

- [Proxmox VE administration guide — system software updates](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#sysadmin_system_software_updates)
- Local manual: `man apt-get`.
