# Host System Baseline

**Date:** December 11, 2026  
**Status:** CPU topology, storage layout and Proxmox storage availability verified. Network and security validation pending.

## Purpose

Capture the running system's configuration before applying updates or security changes. This provides a comparison point for troubleshooting, capacity planning and post-change verification.

## Observed node Summary

| Metric | Value |
| --- | --- |
| Node | pve01 |
| CPU | Intel Core i7-9700T @ 2.00 GHz |
| Logical CPUs / sockets | 8 / 1 |
| Proxmox VE | 9.3.1 |
| Kernel | 7.0.14-30-pve |
| Boot mode | EFI (Secure Boot) |
| RAM | 1.73 GiB used of 15.40 GiB (11.24%) |
| Root filesystem | 4.22 GiB used of 93.93 GiB (4.49%) |
| Swap | 0 B used of 8.00 GiB |
| CPU usage | 0.12% |
| I/O delay | 0.06% |
| Load average | 0.22, 0.11, 0.04 |
| KSM sharing | 0 B |
| Uptime | 1 minute 29 seconds |

Resource usage is a point-in-time reading, not a benchmark. Root filesystem capacity is not total SSD capacity or guest storage capacity.

![Node Summary](screenshots/01-node-summary.webp)

*Initial node resources, firmware boot mode and repository status.*

## Repository warning

The node reports an enabled enterprise repository that requires a valid subscription. This may explain the failed package database update observed in Phase 1, but the actual task error must be reviewed before attributing the failure to the repository.

No repository changes or updates were performed during this baseline check. Later troubleshooting confirmed an interrupted original task and separate HTTP 401 errors, which were resolved by configuring the no-subscription channel.

## Command 1 - `lscpu`

**Name:** List CPU architecture information.  
**Purpose:** Report processor architecture, topology, feature flags and kernel-reported vulnerability status.  
**Syntax executed:** `lscpu` (no arguments, using the default report).  
**Impact:** Read-only.  
**Reason:** Confirm the CPU model, actual core count and virtualization capabilities before allocating guest vCPUs.

| Field | Observed result | Meaning |
| --- | --- | --- |
| Architecture | x86_64 | 64-bit x86 architecture |
| CPU op-modes | 32-bit, 64-bit | Supported operating modes |
| CPU(s) / online list | 8 / 0–7 | All eight logical CPUs online |
| Model name | Intel Core i7-9700T @ 2.00 GHz | Exact processor model and nominal base frequency |
| Thread(s) per core | 1 | One hardware thread per physical core |
| Core(s) per socket / sockets | 8 / 1 | Eight physical cores |
| CPU min / max MHz | 800 / 4300 | Reported frequency limits, not sustained operating speed |
| Virtualization | VT-x | Hardware-assisted virtualization capability |
| Flags | vmx, ept, aes | Intel virtualization extensions, extended page tables and AES instruction support |
| L3 cache | 12 MiB | Shared last-level cache |
| NUMA nodes | 1 | One reported NUMA memory locality domain |

**Result:** Matches hardware expectations. VT-x and EPT capabilities are visible, although an actual KVM guest test and IOMMU validation are separate tasks. The complete private capture also records kernel-reported CPU vulnerability status, including one unresolved finding. The finding was subsequently identified as Gather Data Sampling (GDS) and mitigated, as documented in [CPU Vulnerability Remediation](CPU-Vulnerability-Remediation.md) with before/after results. This report is not a comprehensive vulnerability scan.

**Alternative:** The node Summary provides a quick graphical overview, while `lscpu` provides topology and CPU features in more detail.

![CPU topology](screenshots/02-lscpu.webp)

*CPU architecture and virtualization capabilities. The public baseline capture was cropped while the finding was unresolved, and the remediation report now documents the finding and validated outcome.*

## Next validation

See [Storage Verification](Storage-Verification.md) for the completed storage checks. Initial network verification and repository troubleshooting were subsequently completed, as documented in [Network Verification](Network-Verification.md) and [Package Repository Configuration](Package-Repository-Configuration.md). Microcode assessment and GDS remediation were subsequently completed, as documented in [CPU Vulnerability Remediation](CPU-Vulnerability-Remediation.md).
