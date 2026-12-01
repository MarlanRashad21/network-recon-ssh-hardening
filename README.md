# Network Reconnaissance & SSH Hardening

## Project Overview
This project demonstrates network reconnaissance, service enumeration, security configuration assessment, and SSH hardening within a controlled virtual lab environment. The objective was to identify exposed services, assess existing security configurations, implement security improvements, and validate the changes.

## Lab Environment
- **Hypervisor:** Oracle VirtualBox
- **Scanning Machine:** Kali Linux (192.168.56.101)
- **Target Machine:** Ubuntu Linux (192.168.56.103)
- **Network Configuration:** Host-only adapter
- **Tools:** Nmap, OpenSSH, Linux CLI

## 1. Network Reconnaissance
Configured both virtual machines on a host-only network and verified connectivity using ICMP ping requests. Successful responses with 0% packet loss confirmed communication between the two machines.

![Network Connectivity](00-network-connectivity.png)

## 2. Service Enumeration
Performed an initial Nmap service detection scan followed by a comprehensive scan of all 65,535 TCP ports.

![Initial Nmap Scan](01-initial-nmap-scan.png)

**Findings:**
- Target host was active and reachable.
- Port 22/TCP was open.
- OpenSSH 9.6p1 was identified.
- The remaining 65,534 TCP ports were closed.

## 3. SSH Security Assessment
Reviewed the effective SSH server configuration to identify opportunities for security hardening.

![SSH Baseline](03-ssh-baseline-configuration.png)

| Configuration | Initial Setting |
|---|---|
| PermitRootLogin | without-password |
| MaxAuthTries | 6 |
| PasswordAuthentication | yes |
| PubkeyAuthentication | yes |

The assessment identified opportunities to restrict privileged remote access and reduce permitted authentication attempts.

## 4. Security Hardening
Modified the SSH configuration file located at `/etc/ssh/sshd_config`.

![SSH Hardening](04-ssh-hardening-validation.png)

| Configuration | Before | After |
|---|---|---|
| PermitRootLogin | without-password | no |
| MaxAuthTries | 6 | 3 |

These changes disabled direct root authentication over SSH and reduced the number of authentication attempts permitted per connection.

## 5. Remediation Validation
Validated the updated SSH configuration for syntax errors before restarting the SSH service.

![Remediation Validation](04-ssh-hardening-validation.png)

![Connection Validation](05-ssh-connection-validation.png)

Confirmed the updated configuration settings and verified the server's ED25519 host key fingerprint using SHA-256.

Successfully established an SSH connection from Kali Linux to Ubuntu using a standard user account, confirming that legitimate remote access remained functional after remediation.

## 6. Key Takeaways
- Network reconnaissance and port scanning
- Service identification and enumeration
- Linux security configuration assessment
- SSH hardening and access control
- Configuration validation
- Security remediation and verification

## Conclusion
This project demonstrates a practical security assessment workflow, from initial network discovery through remediation and validation. The implemented changes strengthened SSH access controls while maintaining legitimate administrative connectivity.

## Future Improvements
- Implement key-based authentication and disable password authentication.
- Configure automated protection against repeated authentication failures.
- Review and apply available security updates.
