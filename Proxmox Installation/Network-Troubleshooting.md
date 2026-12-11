# Management Network Troubleshooting

**Date:** December 10, 2026  
**Status:** Resolved — management network connectivity restored.

## Incident

After installing Proxmox VE, I attempted to access the web management interface from my ASUS laptop. The browser could not reach the server.

## Diagnostic tests

From Windows PowerShell, I used the following commands (management address omitted from public examples):

```powershell
ping <management-ip>
Test-NetConnection <management-ip> -Port 8006
```

| Test | Before corrective action | After corrective action |
| --- | --- | --- |
| ICMP | Destination host unreachable | Successful replies, observed 3–6 ms, TTL 64 |
| TCP 8006 | Connection failed | TcpTestSucceeded: True |

The initial ping returned unreachable messages from the laptop itself. The displayed 0% packet loss did not indicate successful communication with the server.

## Root cause and resolution

The server was configured to use its wired network interface but the Ethernet cable had not been connected to the router. I connected the Dell's RJ45 interface to a router LAN port and repeated both tests from the laptop over Wi-Fi.

Both tests passed after connecting the cable. No firewall, router DHCP, or Proxmox IP changes were needed. TCP reachability verifies the management port is accessible, but web authentication is a separate validation step.

## Lessons learned

- Check physical connectivity (OSI Layer 1) before changing network configuration.
- Distinguish ICMP error messages from successful echo replies.
- Test the application-specific TCP port in addition to basic network reachability.
- Verify the result after applying a corrective action.

## Evidence

The initial failure and successful ICMP/TCP tests were captured. Public copies have IP addresses redacted; image upload is pending.

## Interview talking point

I resolved an unreachable hypervisor by testing ICMP and the management TCP port, identifying a disconnected Ethernet link, and retesting after restoring the physical connection. This avoided unnecessary changes to the firewall or static network configuration.
