# BIOS Configuration – Dell OptiPlex 7070 Micro

**Date:** December 9, 2026  
**Phase:** Hardware preparation / pre-installation  
**Status:** Settings photographed; final save and boot verification pending.

## Objective

Before installing Proxmox VE, I reviewed the BIOS settings on my Dell OptiPlex 7070 Micro. The main purpose was to make sure hardware virtualization was enabled, the storage controller was configured appropriately, and the server could support remote management while keeping unnecessary features to a minimum.

## Accessing the BIOS

I restarted the OptiPlex and entered the BIOS using **F2** during startup. I reviewed the virtualization, security, power management, networking and storage settings. The following table records the values visible in my BIOS photos; it does not imply that every value was changed from its original setting.

## Configuration summary

| Setting | Observed value |
|---|---|
| VT for Direct I/O | Enabled |
| Intel Virtualization Technology | Enabled |
| Block Sleep | Enabled |
| Wake on LAN/WLAN | LAN Only |
| Deep Sleep Control | Disabled |
| AC Recovery | Last Power State |
| Intel SGX | Disabled |
| TPM 2.0 Security | Enabled; TPM On checked |
| Secure Boot | Enabled |
| Integrated NIC | Enabled; UEFI Network Stack enabled |
| SATA Operation | AHCI |

## Configuration details

| Setting | Purpose |
|---|---|
| VT-d | Supports IOMMU device assignment; passthrough not yet tested. |
| VT-x | Hardware-assisted CPU virtualization for KVM virtual machines. |
| Block Sleep | Prevents the supported system sleep mode while services are running. |
| Wake on LAN | Supports remote startup over Ethernet; not yet tested. |
| Deep Sleep Control | Disabled to retain remote wake capability at the expense of standby power. |
| AC Recovery | Restores the previous power state after an AC interruption. |
| Intel SGX | Disabled because planned workloads do not require SGX enclaves. |
| TPM 2.0 | Available for platform security; no TPM clear selected. |
| Secure Boot | Retains firmware boot signature verification. |
| Integrated NIC | Enables wired management without PXE boot. |
| AHCI | Uses AHCI instead of firmware RAID mode for the SATA controller. |

## Networking adjustment

The integrated NIC was initially configured as **Enabled w/PXE**. I selected **Enabled** instead because I plan to install Proxmox from a USB drive, not over the network. The UEFI Network Stack remains enabled. Ethernet will be used for remote management, but network isolation is a separate task that still needs to be implemented and tested.

## Photographic evidence

The eleven original BIOS photographs are retained in the local documentation package. Upload to this repository is pending.

## Validation and next steps

Dell hardware diagnostics passed according to my initial testing. The photos confirm the selected BIOS values, but do not independently establish that the settings were saved or that Proxmox boots successfully. Before installation I will confirm USB boot support, UEFI boot configuration, and that BIOS administration is not locked. The next step is to apply the settings, prepare a trusted Proxmox installation USB and install the hypervisor after confirming that the existing Windows data is no longer needed.

## Lessons learned

I learned the difference between CPU virtualization (VT-x) and device virtualization (VT-d), as well as how firmware settings affect remote startup, storage compatibility and boot security. These settings provide a foundation for virtualization but do not replace network segmentation or host security controls.
