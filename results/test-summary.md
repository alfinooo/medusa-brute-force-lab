# Laboratory Test Summary

## Environment

- Kali Linux: 192.168.56.102
- Metasploitable 2: 192.168.56.101
- Network: VirtualBox Host-Only

## Results

| Activity | Status |
|---|---|
| Network connectivity | Confirmed |
| Nmap service discovery | Completed |
| FTP service identification | Completed |
| FTP banner inspection | Completed |
| SMB enumeration | Completed |
| Anonymous SMB access verification | Confirmed |
| DVWA identification | Confirmed |
| DVWA module identification | Completed |
| Medusa authentication tests | Not performed |
| Web vulnerability exploitation | Not performed |

## Main Findings

- Two FTP services were identified.
- Samba allowed anonymous session access.
- Anonymous directory listing was possible on the `tmp` share.
- SMBv1 was enabled.
- DVWA was accessible with security level High.

## Final Notes

The results reflect the activities actually performed in the isolated laboratory. Activities not executed were explicitly marked as not performed.
