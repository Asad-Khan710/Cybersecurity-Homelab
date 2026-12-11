# Host System Baseline

**Date:** December 11, 2026  
**Status:** Initial node Summary verified; detailed read-only checks pending.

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

## Repository warning

The node reports an enabled enterprise repository that requires a valid subscription. This may explain the failed package database update observed in Phase 1, but the actual task error must be reviewed before attributing the failure to the repository.

No repository changes or updates were performed during this baseline check.

## Next validation

Read-only checks of CPU topology, partition layout, LVM allocation and Proxmox storage status. Then validate the network configuration and investigate the package update error.

## Evidence

Node Summary screenshot captured; repository upload pending.
