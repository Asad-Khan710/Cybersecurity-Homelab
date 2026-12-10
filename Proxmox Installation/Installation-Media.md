# Proxmox VE — Installation Media

**Status:** Preparation guide; execution and evidence pending.

## Objective

Prepare a verified bootable installer for the Dell OptiPlex 7070 Micro using the ASUS Windows laptop. The existing Windows installation on the Dell will be replaced only after confirming that no data needs to be retained.

## Selected software (December 10, 2026)

- Proxmox VE 9.3-1, x86-64: `proxmox-ve_9.3-1.iso`
- Rufus 4.16, Windows x64
- USB flash drive (8 GB or larger recommended)

## Planned procedure

1. Download the standard x86-64 ISO from the official Proxmox website.
2. Calculate the SHA-256 hash in PowerShell and compare it with the published checksum.
3. Back up the USB contents and disconnect other removable drives.
4. Select the correct USB and ISO in Rufus. Use DD image mode, declining any request to download alternate GRUB files.
5. Wait for Rufus to report completion, safely eject the USB, and test booting on the Dell using its F12 boot menu. Do not install until the target disk and data-retention decision are confirmed.

```powershell
$expected = "cc4fc97b9ac3a5712ad5b665195753571923a18e11f5c2ebb113fdc29a50bd36"
$actual = (Get-FileHash "$env:USERPROFILE\Downloads\proxmox-ve_9.3-1.iso" -Algorithm SHA256).Hash
$actual
$actual -eq $expected
```

A matching checksum establishes that the downloaded bytes match the published reference; it is not independent verification of the publisher's digital signature. A mismatch requires stopping and obtaining a fresh trusted copy.

## Validation checklist

- [ ] ISO downloaded
- [ ] SHA-256 comparison passed
- [ ] Correct USB selected and written successfully
- [ ] Installer booted on the Dell

Evidence will be added only after these checks are performed. Keep credentials, personal identifiers and device serial numbers out of public screenshots.

## References

- [Proxmox ISO downloads and checksums](https://download.proxmox.com/iso/)
- [Proxmox VE installation documentation](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html)
- [Rufus official website](https://rufus.ie/en/)
