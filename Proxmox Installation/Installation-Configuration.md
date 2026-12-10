# Proxmox VE — Installation Configuration

**Date:** December 10, 2026  
**Status:** Installer summary reached; installation pending.

## Storage

| Setting | Selected value |
| --- | --- |
| Target disk | `/dev/nvme0n1` — Samsung 512 GB NVMe |
| Filesystem | ext4 |
| hdsize | 476 GB |
| swapsize | 8 GB |
| maxroot | 96 GB |
| minfree | 16 GB |
| maxvz | Automatic |

I selected ext4 with the standard LVM-thin layout to keep the initial single-drive setup simple and leave memory available for virtual machines. Actual volume sizes will be checked after installation.

## System configuration

| Setting | Selected value |
| --- | --- |
| Country | Canada |
| Time zone | America/Halifax |
| Keyboard | en-us |
| Administrator | root |
| Notification email | Dedicated homelab mailbox |
| Hostname | `pve01.homelab.home.arpa` |
| Management interface | `nic0` (e1000e) |

The installer currently shows a private IPv4 management address, gateway and DNS server. These must be checked against the home network and DHCP allocation before installation. Passwords, email address and hardware MAC address are excluded from public documentation.

## Next steps

- Verify the management subnet, gateway, DNS and static IP availability.
- Confirm existing SSD data can be erased.
- Install Proxmox and validate the web interface, storage and network connectivity.
