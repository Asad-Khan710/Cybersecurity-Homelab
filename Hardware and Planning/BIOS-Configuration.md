# BIOS Configuration – Dell OptiPlex 7070 Micro

**Date:** December 9, 2026  
**Phase:** Hardware preparation / pre-installation  
**Status:** Settings photographed; Windows startup recovery encountered after restart. Proxmox installer boot verified on December 10, 2026.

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

## Configuration details and photographic evidence

### 1. VT for Direct I/O (VT-d)

**Configuration:** Enabled

Supports IOMMU device assignment. Device passthrough has not yet been tested.

![VT for Direct I/O (VT-d) BIOS setting: Enabled](screenshots/01-vt-d.webp)

*Figure 1: VT for Direct I/O (VT-d) — Enabled.*

### 2. Intel Virtualization Technology (VT-x)

**Configuration:** Enabled

Provides hardware-assisted CPU virtualization for KVM virtual machines.

![Intel Virtualization Technology (VT-x) BIOS setting: Enabled](screenshots/02-vt-x.webp)

*Figure 2: Intel Virtualization Technology (VT-x) — Enabled.*

### 3. Block Sleep

**Configuration:** Enabled

Prevents the supported system sleep mode from interrupting running services.

![Block Sleep BIOS setting: Enabled](screenshots/03-block-sleep.webp)

*Figure 3: Block Sleep — Enabled.*

### 4. Wake on LAN/WLAN

**Configuration:** LAN Only

Allows remote startup over wired Ethernet. This functionality will be tested later.

![Wake on LAN/WLAN BIOS setting: LAN Only](screenshots/04-wake-on-lan.webp)

*Figure 4: Wake on LAN/WLAN — LAN Only.*

### 5. Deep Sleep Control

**Configuration:** Disabled

Retains remote wake capability while the system is shut down, at the expense of some standby power.

![Deep Sleep Control BIOS setting: Disabled](screenshots/05-deep-sleep.webp)

*Figure 5: Deep Sleep Control — Disabled.*

### 6. AC Recovery

**Configuration:** Last Power State

Returns the machine to its previous power state after an AC power interruption.

![AC Recovery BIOS setting: Last Power State](screenshots/06-ac-recovery.webp)

*Figure 6: AC Recovery — Last Power State.*

### 7. Intel SGX

**Configuration:** Disabled

The planned workloads do not require SGX enclaves.

![Intel SGX BIOS setting: Disabled](screenshots/07-intel-sgx.webp)

*Figure 7: Intel SGX — Disabled.*

### 8. TPM 2.0 Security

**Configuration:** Enabled; TPM On checked

Keeps platform security capabilities available. The TPM Clear option was not selected.

![TPM 2.0 Security BIOS setting: Enabled; TPM On checked](screenshots/08-tpm-security.webp)

*Figure 8: TPM 2.0 Security — Enabled; TPM On checked.*

### 9. Secure Boot

**Configuration:** Enabled

Retains firmware boot signature verification.

![Secure Boot BIOS setting: Enabled](screenshots/09-secure-boot.webp)

*Figure 9: Secure Boot — Enabled.*

### 10. Integrated NIC

**Configuration:** Enabled; UEFI Network Stack enabled

Enables wired networking without PXE boot. I changed the original Enabled w/PXE selection to Enabled. The UEFI Network Stack remains checked.

![Integrated NIC BIOS setting: Enabled; UEFI Network Stack enabled](screenshots/10-integrated-nic.webp)

*Figure 10: Integrated NIC — Enabled; UEFI Network Stack enabled.*

### 11. SATA Operation

**Configuration:** AHCI

Configures the SATA controller in AHCI mode rather than firmware RAID mode.

![SATA Operation BIOS setting: AHCI](screenshots/11-sata-operation.webp)

*Figure 11: SATA Operation — AHCI.*

## Network isolation

Ethernet will be used for remote management. Network isolation is a separate task that still needs to be implemented and tested before deploying vulnerable virtual machines.

## Validation and next steps

Dell hardware diagnostics passed according to my initial testing. The photos confirm the selected BIOS values, but do not independently establish that the settings were saved or that Proxmox boots successfully. Before installation I will confirm USB boot support, UEFI boot configuration, and that BIOS administration is not locked. The next step is to confirm the intended settings remain saved, prepare a trusted Proxmox installation USB and install the hypervisor after confirming that the existing Windows data is no longer needed.

## Troubleshooting: Windows startup recovery

After configuring the BIOS and restarting the OptiPlex, the existing Windows installation entered automatic recovery and reported that the device could not be repaired. The recovery screen also reported that it could not connect to the network and referenced the log file `C:\WINDOWS\System32\Logfiles\Srt\SrtTrail.txt`.

A possible cause is a mismatch between the AHCI storage controller setting and the storage driver configuration of the existing Windows installation, if Windows was originally installed in RAID mode. The previous storage mode has not been confirmed, so this remains a suspected cause rather than a verified diagnosis. Dell hardware diagnostics had previously passed.

Since I intend to replace Windows with Proxmox VE, I plan to retain AHCI and proceed with a fresh installation once any required data has been backed up. Repairing the existing Windows installation is not necessary for this project.

![Windows startup recovery screen after BIOS configuration](screenshots/12-windows-startup-recovery.webp)

*Figure 12: Windows automatic recovery reported that the device could not be repaired and referenced SrtTrail.txt. Cropped from the original photograph.*

**Status:** Windows recovery remains unresolved; Proxmox installer USB boot passed. Installation to the SSD is pending.

## Lessons learned

I learned the difference between CPU virtualization (VT-x) and device virtualization (VT-d), as well as how firmware settings affect remote startup, storage compatibility and boot security. These settings provide a foundation for virtualization but do not replace network segmentation or host security controls.
