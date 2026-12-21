# Security Mitigations

## 1. FTP Security

Risks:
- Unencrypted communication.
- Weak authentication practices.
- Outdated service versions.

Mitigations:
- Prefer SFTP or FTPS.
- Disable unnecessary FTP services.
- Enforce strong passwords.
- Monitor authentication attempts.
- Keep services updated.

## 2. SMB Security

Risks:
- Anonymous access.
- Exposure of shared resources.
- Outdated SMBv1 protocol.

Mitigations:
- Disable SMBv1.
- Restrict anonymous sessions.
- Review share permissions.
- Apply least-privilege policies.
- Monitor access logs.

## 3. Web Application Security

Risks:
- Brute-force attempts.
- SQL Injection.
- Cross-Site Scripting (XSS).
- Command Injection.

Mitigations:
- Implement authentication rate limits.
- Use parameterized SQL queries.
- Validate user input.
- Encode output.
- Apply secure development practices.

## 4. General Recommendations

- Keep software updated.
- Monitor security events.
- Use strong and unique passwords.
- Restrict network access.
- Disable unnecessary services.
- Perform regular security assessments.

## Conclusion

Security requires multiple layers of protection, including secure configurations, proper authentication controls, software updates and continuous monitoring.