# 1. Network Build

[← Back to overview](../README.md) · [Next: Firewall Rules →](02-firewall-rules.md)

## Firewall placement

Starting the build in Proxmox, the first thing I needed was the firewall, which in this case is OPNsense. The main requirement was that the lab could reach the internet but could not reach any other part of my home network. Because I planned to simulate attacks, I wanted the lab as segmented as possible, so the firewall acts as the bridge between the WAN (home network) and the LAN (lab network).

## Proxmox bridges

| Bridge | Role |
|--------|------|
| `vmbr0` | WAN side. OPNsense talks to the home router to send and receive internet traffic. |
| `vmbr1` | LAN side. OPNsense receives all traffic coming from inside the lab. |

## Addressing issue

Like any good build, issues popped up immediately. I had originally planned to give the lab network a particular private address range, but that range was already in use by devices on my home network. The plan changed to creating a new set of addresses for both:

- **Native VLAN**: hosts all of the servers and admin stations
- **Workstation VLAN (VLAN20)**: hosts the user workstations

> IP addresses and subnets are intentionally omitted.
