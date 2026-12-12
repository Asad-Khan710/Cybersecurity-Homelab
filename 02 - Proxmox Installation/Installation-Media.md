# Proxmox VE - Installation Media

**Date:** December 10, 2026  
**Status:** ISO verified, USB written and UEFI boot validation passed.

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

**Result: PASS.** The displayed hash matches the published reference, ignoring hexadecimal letter case. The command shown calculated the hash, while the comparison was performed separately. This verifies integrity relative to the trusted checksum, not independent publisher-signature verification.

![SHA-256 verification in PowerShell](screenshots/01-iso-sha256-verification.webp)

*Figure 1 - Calculated SHA-256 checksum, with personal account path redacted.*

## 2. USB preparation

The 16 GB Imation USB and the Proxmox ISO were selected in Rufus. Rufus detected the ISOHybrid image and indicated that ISO/file-copy mode was unsupported, so DD mode was automatically enforced. This is expected for the Proxmox installer. Following the write operation, Rufus displayed a green READY bar, the PVE volume label and multiple partitions.

**Result:** Rufus reported write completion. Subsequent boot testing passed.

![Rufus configuration](screenshots/02-rufus-configuration.webp)

*Figure 2 - Proxmox ISO selected on the 16 GB USB drive.*

![DD image mode notification](screenshots/03-dd-image-mode.webp)

*Figure 3 - Rufus automatically enforces DD image writing mode.*

![Completed USB imaging](screenshots/04-bootable-usb-completed.webp)

*Figure 4 - Rufus reports READY after writing the installer.*

## 3. UEFI boot validation

The Dell detected the USB in its BIOS boot sequence as UEFI: Imation Classic PMAP. I selected the USB from the F12 one-time boot menu and successfully reached the Proxmox VE 9.3 installer menu.

| Check | Result |
| --- | --- |
| BIOS revision | 1.35.0 |
| Boot mode | UEFI |
| Secure Boot | ON |
| Installer menu | Loaded successfully |

**Result: PASS.** No need to disable Secure Boot for the installer boot. The installer boot was validated before proceeding to disk installation.

![BIOS UEFI USB detection](screenshots/05-bios-uefi-usb-detection.webp)

*UEFI boot device detected.*


![F12 one-time boot menu](screenshots/06-f12-uefi-boot-menu.webp)

*USB selected with Secure Boot enabled.*


![Proxmox installer boot menu](screenshots/07-proxmox-installer-boot.webp)

*Proxmox VE 9.3 installer loaded.*


The graphical installer was selected because a local monitor and keyboard were available. Terminal and serial console modes were not needed.

## 4. Installer hardware detection

The graphical installer detected the internal Samsung MZALQ512HBLU-00BL2 NVMe SSD as `/dev/nvme0n1` (476.94 GiB, nominal 512 GB). Selected storage options are recorded in [Installation Configuration](Installation-Configuration.md). The target was identified before installation.

![NVMe installation target](screenshots/08-nvme-target.webp)

*Samsung NVMe SSD detected by the installer.*


## Troubleshooting and lessons learned

- An ISOHybrid warning is informational in this case, not an installation failure.
- DD mode writes the disk image directly, so multiple partitions after imaging are expected. Do not reformat them when prompted by Windows.
- A successful USB write does not establish bootability. The subsequent UEFI boot test confirmed that the installer menu loads.
- Confirm backups and the target disk before beginning the destructive installation.

## Validation checklist

- [x] ISO downloaded
- [x] SHA-256 comparison passed
- [x] Correct USB selected and write completion reported
- [x] Installer booted on the Dell
- [ ] Target SSD and data-retention decision confirmed

## Evidence

Eight installation media and hardware detection images are embedded above. Identifying information is omitted from public evidence. See the [screenshot index](screenshots/README.md) for direct links.

## Interview talking point

Before installing the hypervisor, I calculated the installer SHA-256 hash in PowerShell and compared it with the official checksum. I then wrote the ISO in DD mode using Rufus. I distinguished successful media creation from successful boot validation rather than assuming both had passed.

## References

- [Official Proxmox VE 9.3 ISO and SHA-256](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso/proxmox-ve-9-3-iso-installer)
- [Proxmox VE installation documentation](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html)
- [Rufus official website](https://rufus.ie/en/)
