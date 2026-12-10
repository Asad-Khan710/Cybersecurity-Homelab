# Homelab Activity Log

A chronological record of the work I have completed while building my cybersecurity and enterprise IT homelab. This log records actual configurations, tests, results and troubleshooting. Detailed procedures and screenshots are linked under each phase.

**Last updated:** December 10, 2026

## Initial hardware setup — December 2026 (exact date not recorded)

- Acquired a Dell OptiPlex 7070 Micro as a dedicated homelab server with an Intel Core i7, 16 GB DDR4 RAM and a 500 GB SSD.
- Checked SSD health using CrystalDiskInfo — **92% health**, as reported during initial testing (screenshot not currently available).
- Ran Dell's built-in hardware diagnostics — all tests passed, as reported during initial testing.
- Selected Proxmox VE as the bare-metal hypervisor and planned wired Ethernet management from my ASUS laptop.
- Created the GitHub repository to document the build, configurations, troubleshooting and future labs.

**Documentation:** [Hardware Selection and Validation](Hardware%20and%20Planning/HardwareAndPlanning.md)

## December 9, 2026 — BIOS configuration and troubleshooting

- Entered the Dell BIOS using F2 and reviewed virtualization, security, power, storage and networking settings.
- Confirmed Intel VT-x and VT-d were enabled for hardware-assisted virtualization and potential device passthrough.
- Configured/reviewed Block Sleep (enabled), Wake on LAN (LAN Only), Deep Sleep Control (disabled) and AC Recovery (Last Power State).
- Reviewed security settings: Intel SGX disabled, TPM 2.0 enabled and Secure Boot enabled.
- Changed the integrated NIC from Enabled w/PXE to Enabled, leaving the UEFI Network Stack enabled.
- Recorded SATA Operation set to AHCI.
- Captured BIOS photographs documenting the selected settings. Persistence after restart and functionality of remote wake and passthrough have not yet been validated.
- Encountered Windows automatic recovery after restarting the Dell. Windows reported that it could not repair the device.
- Identified a possible storage-controller/driver mismatch related to AHCI as a troubleshooting hypothesis; the cause has not been confirmed.
- Documented the recovery screen and decided to proceed with the planned Proxmox installation after confirming that no existing data needs to be retained.

**Documentation:** [BIOS Configuration and Evidence](Hardware%20and%20Planning/BIOS-Configuration.md)

## December 10, 2026 — Proxmox installation media

- Downloaded the Proxmox VE 9.3-1 ISO on my ASUS laptop.
- Calculated the ISO's SHA-256 hash using PowerShell's `Get-FileHash` command — matched the published reference checksum.
- Prepared a 16 GB Imation USB flash drive using Rufus 4.16.2245.
- Selected the Proxmox ISO in Rufus; the displayed settings were GPT and UEFI (non-CSM).
- Rufus detected the ISOHybrid image and automatically enforced DD image writing mode.
- Completed USB imaging — Rufus displayed a green READY status and the PVE volume label with multiple partitions.
- Captured four screenshots covering checksum verification, Rufus configuration, DD mode and completed imaging.
- Uploaded the screenshots to GitHub and embedded them in the installation-media documentation.

**Documentation:** [Proxmox Installation Media](Proxmox%20Installation/Installation-Media.md) · [Screenshots](Proxmox%20Installation/screenshots/README.md)

## Current status

The ISO has been verified and the installation USB has been written successfully. Booting from the USB, confirming the installation target and data-retention decision, and installing Proxmox remain pending.

Future work will be added chronologically as it is completed, including configuration, validation results, errors and their resolutions, and links to supporting evidence.
