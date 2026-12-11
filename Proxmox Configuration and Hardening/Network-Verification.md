# Network Verification

**Date:** December 11, 2026  
**Status:** Initial interface verification complete; bridge membership, routes and DNS pending.

## Objective

Verify the existing host management network before changing repositories or firewall settings. No network configuration changes have been made.

## 1. Interface addresses and states

```bash
ip -br addr
```

**Name:** IP networking utility (iproute2).  
**Arguments:** `-br` is the brief display option; `addr` is the address-management object, which defaults to showing addresses when no action is specified.  
**Purpose:** List network interfaces, operational states and assigned addresses.  
**Impact:** Read-only in this invocation.  
**Reason:** Verify that the static management address is assigned to the bridge rather than directly to the physical Ethernet interface.

| Interface | State | Address / interpretation |
| --- | --- | --- |
| lo | UNKNOWN | IPv4 and IPv6 loopback; UNKNOWN is normal for this virtual interface |
| nic0 | UP | Wired interface; no IP address displayed |
| wlo1 | DOWN | Wireless interface; no IP address displayed |
| vmbr0 | UP | Expected static management IPv4 /24 and IPv6 link-local /64 |

The bridge IPv4 address matches the installation configuration. The link-local IPv6 address is not globally routable. The physical interface and bridge states are consistent with the intended bridged configuration, but membership must be verified separately. The interface listing does not prove Internet access, firewall isolation or DNS functionality.

**Alternative:** `ip addr show` provides more detailed address information; `ip -br link` summarizes link states. Neither alternative has been executed as part of this check.

**Evidence:** Redacted interface screenshot prepared; upload pending. Actual management addresses are omitted from public documentation.

## Next checks

Inspect bridge membership and persistent network configuration, routing and DNS. Then investigate the package update failure.
