# 2. Firewall Rules

[← Previous: Network Build](01-network-build.md) · [Next: Servers and Endpoints →](03-servers-and-endpoints.md)

## LAN rules (native VLAN)

The LAN rules cover all native VLAN traffic: communication between the DC, the admin workstation, and Splunk over `vmbr1`. All traffic passing through the firewall on the native VLAN is also logged to Splunk.

**Rules created:**

- _To be documented_

_Screenshot of the OPNsense LAN rule set: coming soon_

## VLAN20 rules (workstations)

Goal: strong segmentation to prevent any north-south or east-west traffic from the workstation VLAN.

**Rules created:**

- _To be documented_

_Screenshot of the VLAN20 rule set: coming soon_
