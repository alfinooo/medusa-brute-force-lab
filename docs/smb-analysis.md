# SMB Security Analysis

## 1. Service Identification

The SMB service was identified on the Metasploitable 2 machine.

- Ports: 139/tcp and 445/tcp
- Service: Samba
- Version: 3.0.20-Debian
- Workgroup: WORKGROUP
- SMB protocol: SMBv1

## 2. Enumeration

The following tools were used:

- Nmap
- smbclient
- enum4linux

The enumeration identified the following shared resources:

| Share | Type |
|---|---|
| print$ | Disk |
| tmp | Disk |
| opt | Disk |
| IPC$ | IPC |
| ADMIN$ | IPC |

## 3. Anonymous Access

Anonymous access was confirmed using smbclient.

The `tmp` share allowed anonymous directory listing.

Write permission was not confirmed during the analysis.

## 4. Security Risks

The findings indicate potential security concerns:

- Anonymous access to SMB resources.
- Exposure of directory and share information.
- Use of the outdated SMBv1 protocol.
- Legacy Samba software.

## 5. Mitigation

Recommended security measures:

- Disable SMBv1.
- Restrict anonymous access.
- Review share permissions.
- Apply least-privilege access policies.
- Upgrade Samba to a supported version.
- Monitor authentication and access logs.

## 6. Conclusion

The analysis identified anonymous SMB access and an outdated protocol configuration. These findings demonstrate the importance of restricting shared resources and maintaining updated network services.