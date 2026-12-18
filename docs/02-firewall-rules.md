# 2. Firewall Rules

[← Previous: Network Build](01-network-build.md) · [Next: Servers and Endpoints →](03-servers-and-endpoints.md)

## LAN rules (native VLAN)

The LAN rules cover all native VLAN traffic: communication between the DC, the admin workstation, and Splunk over `vmbr1`. All traffic passing through the firewall on the native VLAN is also logged to Splunk.

OPNsense reads these rules from top to bottom and uses the first match:

| # | Rule | Action |
|---|------|--------|
| 1 | Lab DNS to the firewall | Allow |
| 2 | Servers' time sync to the firewall | Allow |
| 3 | Domain controller to anything else outbound | Block |
| 4 | Admin workstation to the firewall's web page | Allow |
| 5 | Everyone else to the firewall's web page | Block |
| 6 | Lab to home and private networks | Block |
| 7 | Web traffic | Allow |
| 8 | Ping | Allow |
| 9 | Everything else | Block |

![OPNsense LAN rules](../images/lan-firewall-rules.png)

## VLAN20 rules (workstations)

Goal: strong segmentation to limit north-south and east-west traffic from the workstation VLAN to only what's needed.

Because this is a test environment, I blocked everything the workstations didn't need. They can reach the internet for web traffic and ping, but they can't reach my home network or open the Splunk and OPNsense web pages. On the server network, they can only reach the domain controller for logins and Splunk's log-receiving port.

![OPNsense workstation VLAN rules](../images/workstation-vlan-firewall-rules.png)
