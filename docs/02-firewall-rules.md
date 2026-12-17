# 2. Firewall Rules

[← Previous: Network Build](01-network-build.md) · [Next: Servers and Endpoints →](03-servers-and-endpoints.md)

## LAN rules (native VLAN)

The LAN rules cover all native VLAN traffic: communication between the DC, the admin workstation, and Splunk over `vmbr1`. All traffic passing through the firewall on the native VLAN is also logged to Splunk.

**Rules created:**

- _To be documented_

_Screenshot of the OPNsense LAN rule set: coming soon_

## VLAN20 rules (workstations)

Goal: strong segmentation to prevent any north-south or east-west traffic from the workstation VLAN.

Because this is a test environment, I blocked everything the workstations didn't need. They can reach the internet for web traffic and ping, but they can't reach my home network or open the Splunk and OPNsense web pages. On the server network, they can only reach the domain controller for logins and Splunk's log-receiving port.

_Screenshot of the VLAN20 rule set: coming soon_
