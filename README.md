# Home Lab SOC

A home lab built on Proxmox to simulate a small corporate network and practice SOC work. It currently runs:

- **OPNsense** firewall
- **Windows Server 2025** domain controller
- **Splunk** SIEM
- **Windows 11** endpoints (admin and user workstations)

## Goal

For this home lab I wanted to do my best to simulate a real work environment for Windows 11 endpoints, and see what would happen to the network if it were attacked by external or internal threat actors. That meant building an environment with a firewall, domain controller, SIEM, and active endpoints.

## Network Topology

<img width="1540" height="802" alt="Homelab Network Topology drawio (2)" src="https://github.com/user-attachments/assets/8e392d27-fa8a-4013-b96b-d3243078505c" />

## Documentation

| # | Section | What it covers |
|---|---------|----------------|
| 1 | [Network Build](docs/01-network-build.md) | Proxmox bridges, OPNsense placement, lab segmentation |
| 2 | [Firewall Rules](docs/02-firewall-rules.md) | LAN (native VLAN) rules and VLAN20 workstation rules |
| 3 | [Servers and Endpoints](docs/03-servers-and-endpoints.md) | Domain controller, Splunk, workstations, AD test users |
| 4 | [Hardening](docs/04-hardening.md) | Firewall hardening and user hardening |
| 5 | [Splunk (SPL)](docs/05-splunk.md) | Searches and detections |

> **Note:** IP addresses and subnets are intentionally left out of this documentation.
