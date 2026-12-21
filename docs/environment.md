# Environment Setup

## Laboratory Architecture

The laboratory consists of two virtual machines running in an isolated network.

| Machine | Operating System | IP Address |
|---|---|---|
| Attacker | Kali Linux | 192.168.56.102 |
| Target | Metasploitable 2 | 192.168.56.101 |

## Virtualization

- VirtualBox was used to run both virtual machines.
- Both machines were configured to communicate through a Host-Only network.
- Connectivity between the machines was confirmed using ICMP (ping).

## Tools

| Tool | Purpose |
|---|---|
| Nmap | Network service discovery |
| Netcat | Service banner identification |
| smbclient | SMB share inspection |
| enum4linux | SMB information enumeration |
| Medusa | Authentication auditing tool |
| DVWA | Web application security laboratory |

## Scope

All activities were conducted within the isolated virtual laboratory.

No external systems were included in the assessment.
