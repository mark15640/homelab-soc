# 4. Hardening

[← Previous: Servers and Endpoints](03-servers-and-endpoints.md) · [Next: Splunk (SPL) →](05-splunk.md)

## Firewall hardening

OPNsense filters the traffic that leaves the lab network (`vmbr1`). Web traffic to the internet is allowed only on ports 80 (HTTP) and 443 (HTTPS). DNS and time sync go through the firewall, ping is allowed for troubleshooting, and everything else is blocked.

Blocked traffic is logged and sent to Splunk for monitoring.

## User hardening

A domain Group Policy enforces password complexity for all domain accounts. It also locks an account after repeated failed logins, which helps stop password guessing.

### LLMNR and NetBIOS

LLMNR and NetBIOS name resolution were turned off through an Active Directory Group Policy. Without this policy, a PC that can't resolve a hostname through DNS asks every device on the local network. An attacker could answer that request, pretend to be the device, and capture the user's password hash.
