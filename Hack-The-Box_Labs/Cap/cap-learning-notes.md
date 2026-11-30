# HTB — Cap: Learning Retrospective

| Field | Details |
| --- | --- |
| Platform | Hack The Box Labs |
| Machine | Cap |
| Difficulty | Easy |
| OS | Linux |
| Date | 2026-11-30 |
| Status | User and root objectives completed |
| Focus | Web security, network analysis, Linux privilege boundaries |

## Overview

Cap was my first completed HTB machine. The exercise demonstrated how several individually distinct security weaknesses can combine into a full system compromise. I worked through the guided tasks, using AI for progressive hints and network troubleshooting rather than following a complete walkthrough.

These notes summarize my own learning and omit flags, credentials, target addresses and machine-specific exploitation instructions to keep the repository suitable for public sharing.

## Methodology and progress

| Stage | What I did | What I learned |
| --- | --- | --- |
| Reconnaissance | Enumerated exposed services with Nmap. | Port scanning establishes the initial attack surface. |
| Web enumeration | Inspected HTML and HTTP redirects using curl. | Links and redirects reveal application functionality and resource identifiers. |
| Access control | Investigated how stored network snapshots were identified and accessed. | Predictable identifiers must not substitute for authorization checks. |
| Traffic analysis | Inspected a downloaded packet capture and recognized a cleartext FTP authentication exchange. | Packet captures can contain sensitive application-layer data. |
| Initial access | Investigated credential reuse across exposed services and established an SSH session. | A compromised password can affect multiple services. |
| Local enumeration | Inspected Linux file capabilities using getcap. | Executables may possess privileged capabilities even without the SUID bit. |
| Privilege escalation | Identified a dangerously privileged interpreter and demonstrated the impact of its configuration in the lab. | General-purpose interpreters should not receive unnecessary identity-changing privileges. |

## 1. Reconnaissance and web enumeration

I started with Nmap and identified FTP, SSH and HTTP as exposed services. Rather than immediately searching for version-specific exploits, I investigated the web application's functionality using curl and HTML inspection.

I initially missed a link because grep is case-sensitive. Using case-insensitive matching would have made discovery easier:

```bash
curl -s http://<authorized-lab-host>/ | grep -i snapshot
```

I also learned that an HTTP redirect can reveal a resource location. Inspecting response headers is useful when an application does not return the expected page:

```bash
curl -i http://<authorized-lab-host>/
```

## 2. Broken access control and packet captures

The application exposed stored network captures through resource identifiers. I initially assumed that identifiers started at one and that a redirect necessarily meant a resource did not exist. Neither assumption is generally reliable.

An Insecure Direct Object Reference (IDOR) occurs when a user-controlled object reference is used without adequate object-level authorization. Sequential identifiers are not inherently vulnerable; missing authorization is the underlying issue. An unsuccessful request alone does not establish whether an object is absent or access is denied.

A PCAP stores captured network packets, whereas netstat describes network connections and sockets. I initially investigated connection metadata before returning to the capture functionality. This distinction helped me focus on the correct data source.

## 3. Packet analysis and cleartext protocols

I initially used cat to inspect a binary capture. Although readable protocol messages appeared, a proper packet analyzer is more appropriate. The capture revealed an FTP authentication exchange in cleartext, including a successful login.

Useful general-purpose inspection tools for authorized captures:

```bash
file capture.pcap
strings capture.pcap
tcpdump -nn -r capture.pcap
wireshark capture.pcap
```

FTP does not encrypt credentials by default. This illustrates CWE-319 (Cleartext Transmission of Sensitive Information). Captures should be treated as sensitive artifacts, especially when they include unencrypted authentication exchanges.

Credential reuse compounds the impact: exposure in one protocol can undermine another service, even if the second protocol encrypts its own traffic.

## 4. SSH troubleshooting: VPN MTU

The most unexpected obstacle was an SSH handshake that stalled before password authentication. Verbose SSH output showed that the TCP connection and algorithm negotiation succeeded, but key exchange did not complete. Changing the key exchange algorithm did not resolve the problem.

Interface inspection showed:

| Interface | Initial MTU |
| --- | ---: |
| eth0 | 1280 bytes |
| tun0 | 1500 bytes |

Reducing the tunnel MTU to 1200 did not fix the issue. ICMP tests with fragmentation disabled produced the following results:

| ICMP payload | IPv4 packet size | Observed loss |
| ---: | ---: | ---: |
| 1000 bytes | 1028 bytes | 0% (2 probes) |
| 1100 bytes | 1128 bytes | 0% (2 probes) |
| 1172 bytes | 1200 bytes | 100% (3 probes) |

Reducing the tunnel MTU to 1100 resolved the SSH connection problem:

```bash
sudo ip link set dev tun0 mtu 1100
```

The observations are consistent with a path MTU or VPN encapsulation issue; they do not establish the exact point where packets were dropped. OpenVPN adds protocol overhead, which can make a packet too large for the underlying path. Smaller tunnel packets also influence TCP segment sizing on new connections.

The change is temporary. For this VPN profile, a persistent local configuration can be tested using `tun-mtu 1100`. This is a conservative workaround for this environment, not a universal optimal MTU.

**Lesson:** distinguish transport and handshake failures from authentication failures before rejecting a credential hypothesis.

## 5. Linux capabilities and privilege escalation

Linux capabilities divide traditionally root-only privileges into smaller units. File capabilities can grant selected privileges to programs upon execution, independently of whether a file has the SUID bit.

For authorized local security audits, file capabilities can be inventoried with:

```bash
getcap -r / 2>/dev/null
```

The stderr redirection removes errors from virtual filesystems such as `/proc` and `/sys`, though it can also hide permission errors and should not be mistaken for proof of complete coverage.

| Capability | Meaning |
| --- | --- |
| CAP_SETUID | Allows certain changes to process user IDs. |
| CAP_NET_BIND_SERVICE | Allows binding to privileged Internet ports. |
| CAP_NET_RAW | Allows raw and packet sockets. |
| CAP_NET_ADMIN | Allows various network administration operations. |

The lab contained a general-purpose interpreter with an identity-changing capability. I recognized why this was dangerous and used my Python knowledge to demonstrate its impact, obtaining root in the authorized lab.

This was a privilege configuration weakness rather than a demonstrated vulnerability in the interpreter itself.

## Defensive recommendations

| Weakness | Mitigation |
| --- | --- |
| Missing object-level authorization | Enforce server-side ownership and permission checks on every resource request, including downloads. |
| Sensitive packet captures | Restrict access, encrypt stored captures where appropriate, minimize retention and redact secrets before sharing. |
| Cleartext FTP authentication | Replace FTP with SFTP or appropriately configured FTPS; retire unnecessary services. |
| Credential reuse | Use distinct credentials, rotate exposed secrets and prefer SSH keys where appropriate. |
| Excessive file capabilities | Audit capability assignments, remove unnecessary privileges and avoid granting powerful capabilities to general-purpose interpreters. |
| VPN path MTU problems | Validate the effective path MTU and configure tunnel MTU or TCP MSS appropriately. |

## Reflection and next steps

- I completed both user and root objectives.
- I used progressive hints for resource enumeration and Linux capabilities, and troubleshooting assistance for the VPN.
- I should improve my familiarity with packet analysis tools rather than relying on raw binary output.
- I should test hypotheses systematically, comparing valid and invalid responses instead of assuming what redirects mean.
- I want to practice local Linux enumeration and privilege configuration auditing further.
- The security lessons also apply to AI systems: agent tool permissions, access to stored artifacts, secret exposure in logs and least-privilege execution environments.

## Further reading

- [OWASP — Insecure Direct Object Reference Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [MITRE — CWE-319](https://cwe.mitre.org/data/definitions/319.html)
- [Linux capabilities manual](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [RFC 1191 — Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)

All practical testing was performed in an authorized Hack The Box environment.
