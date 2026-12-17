# 3. Servers and Endpoints

[← Previous: Firewall Rules](02-firewall-rules.md) · [Next: Hardening →](04-hardening.md)

After the firewall was in place, it was time to build a mini work environment.

## Hosts

| Host | OS | Notes |
|------|----|-------|
| Domain Controller | Windows Server 2025 | Active Directory |
| Splunk | Ubuntu Server | SIEM |
| Admin workstation | Windows 11 | Splunk Universal Forwarder installed |
| User workstations | Windows 11 | Splunk Universal Forwarder installed |

The Splunk Universal Forwarder is installed on every host.

## Active Directory test accounts

| Account | Purpose |
|---------|---------|
| `JDOE` | Test user |
| `JSMITH` | Test user |
| `ADMIN` | Admin workstation account |
