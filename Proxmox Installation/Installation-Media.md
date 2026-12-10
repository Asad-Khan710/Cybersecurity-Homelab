# Proxmox VE — Installation Media

**Date:** December 10, 2026  
**Status:** ISO verified and USB written; boot validation pending.

## Objective

Prepare a verified bootable installer for the Dell OptiPlex 7070 Micro using the ASUS Windows laptop. The existing Windows installation on the Dell will be replaced only after confirming that no data needs to be retained.

## Environment

| Component | Observed value |
| --- | --- |
| ISO | `proxmox-ve_9.3-1.iso` |
| Verification | Windows PowerShell 5.1, SHA-256 |
| USB | Imation, 16 GB |
| Writing utility | Rufus 4.16.2245 |
| Displayed partition scheme / target | GPT / UEFI (non-CSM) |
| Write method | DD image mode (enforced by Rufus) |
| Write completion | Green READY status |

## 1. ISO integrity verification

The ISO was downloaded and its checksum calculated on the ASUS laptop using:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\proxmox-ve_9.3-1.iso" -Algorithm SHA256
```

Expected SHA-256 (official Proxmox publication):

```text
cc4fc97b9ac3a5712ad5b665195753571923a18e11f5c2ebb113fdc29a50bd36
```

Observed SHA-256:

```text
CC4FC97B9AC3A5712AD5B665195753571923A18E11F5C2EBB113FDC29A50BD36
```

**Result: PASS.** The displayed hash matches the published reference, ignoring hexadecimal letter case. The command shown calculated the hash; the comparison was performed separately. This verifies integrity relative to the trusted checksum, not independent publisher-signature verification.

## 2. USB preparation

The 16 GB Imation USB and the Proxmox ISO were selected in Rufus. Rufus detected the ISOHybrid image and indicated that ISO/file-copy mode was unsupported, so DD mode was automatically enforced. This is expected for the Proxmox installer. Following the write operation, Rufus displayed a green READY bar, the PVE volume label and multiple partitions.

**Result:** Rufus reported write completion. The USB has not yet been tested on the Dell.

## Troubleshooting and lessons learned

- An ISOHybrid warning is informational in this case, not an installation failure.
- DD mode writes the disk image directly; multiple partitions after imaging are expected. Do not reformat them when prompted by Windows.
- A successful USB write does not establish bootability. The next test is to boot the Dell in UEFI mode.
- Confirm backups and the target disk before beginning the destructive installation.

## Validation checklist

- [x] ISO downloaded
- [x] SHA-256 comparison passed
- [x] Correct USB selected and write completion reported
- [ ] Installer booted on the Dell
- [ ] Target SSD and data-retention decision confirmed

## Evidence

Four screenshots were supplied and reviewed. The Windows account name was redacted in a prepared public copy. The image files are awaiting repository upload; see the [screenshot manifest](screenshots/README.md) for the filenames.

## Interview talking point

Before installing the hypervisor, I calculated the installer SHA-256 hash in PowerShell and compared it with the official checksum. I then wrote the ISO in DD mode using Rufus. I distinguished successful media creation from successful boot validation rather than assuming both had passed.

## References

- [Official Proxmox VE 9.3 ISO and SHA-256](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso/proxmox-ve-9-3-iso-installer)
- [Proxmox VE installation documentation](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html)
- [Rufus official website](https://rufus.ie/en/)
