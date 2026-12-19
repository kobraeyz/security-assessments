
# Network & Mobile Security Assessment

`NETWORK SECURITY` · `VULNERABILITY ASSESSMENT` · `WLAN` · `MOBILE SECURITY`

## 01 // Overview

A simulated enterprise security assessment examining network infrastructure, exposed services, legacy systems, wireless security, and mobile device risks.

The assessment combines practical network enumeration and packet analysis with the development of a proposed wireless and mobile security architecture.

## 02 // Technical Environment

| Component | Specification |
| :--- | :--- |
| Network Enumeration | Nmap |
| Network Visualization | Zenmap |
| Packet Analysis | Wireshark |
| Assessment Scope | Internal IPv4 Network |
| Security Architecture | WLAN, Mobile Devices, BYOD |
| Assessment Type | Vulnerability Analysis & Security Design |

## 03 // Methodology

- Network discovery and topology analysis.
- Port scanning and service enumeration.
- Operating system identification.
- Network packet inspection and protocol analysis.
- Vulnerability identification and risk assessment.
- Wireless and mobile security architecture planning.
- Defensive control selection.

## 04 // Network Topology

Network enumeration identified a topology consistent with a centralized star configuration.

While this architecture supports scalability and fault isolation, dependence on centralized infrastructure introduces a potential single point of failure.

![Figure 01 — Network Topology](./images/01-network-topology.png)

## 05 // Network Vulnerability Assessment

### FTP Service Exposure

Identified an FTP service operating on TCP port 21.

Standard FTP transmits credentials and data without encryption, introducing risks associated with interception and unauthorized disclosure.

![Figure 02 — FTP Service](./images/02-ftp-service.png)

**Recommendation:** Replace plaintext FTP with SFTP or appropriately configured FTPS.

### LDAP Service Exposure

Identified an LDAP service operating on TCP port 389.

LDAP communication without transport encryption may expose authentication credentials and sensitive directory information.

![Figure 03 — LDAP Service](./images/03-ldap-service.png)

**Recommendation:** Verify transport encryption and enforce LDAPS or LDAP with StartTLS.

### Legacy Operating System

Network enumeration identified Windows Server 2012 R2, which has reached the end of standard extended support.

Legacy operating systems introduce increased exposure to known vulnerabilities when adequate security updates are unavailable.

![Figure 04 — Windows Server Detection](./images/04-windows-server-detection.png)

**Recommendation:** Migrate to a supported operating system and establish recurring vulnerability and patch management procedures.

## 06 // Network Traffic Analysis

### ICMP Destination Unreachable

Packet analysis identified an ICMP Destination Unreachable message indicating that a destination port was unreachable.

This observation warrants further investigation into service availability, network connectivity, and firewall configurations.

![Figure 05 — ICMP Destination Unreachable](./images/05-icmp-destination-unreachable.png)

**Recommendation:** Review network access controls, routing configurations, and service availability.

### Cleartext HTTP Communication

Identified an HTTP file transfer transmitted without transport encryption.

Cleartext communication exposes transmitted information to potential interception and manipulation.

![Figure 06 — Cleartext HTTP](./images/06-http-cleartext.png)

**Recommendation:** Enforce HTTPS using appropriately configured TLS.

### TCP ACK Anomaly

Packet analysis identified a TCP ACKed unseen segment event.

This condition may result from incomplete packet captures, packet loss, asymmetric routing, or abnormal session behavior.

![Figure 07 — TCP ACK Anomaly](./images/07-tcp-ack-anomaly.png)

**Recommendation:** Correlate packet captures with network telemetry and IDS/IPS events to determine the underlying cause.

## 07 // Wireless & Mobile Risk Assessment

The following risks represent architectural considerations evaluated during the development of the proposed wireless and mobile security plan.

| Risk | Potential Impact |
| :--- | :--- |
| Insufficient WLAN Encryption | Unauthorized access and interception |
| Rogue Access Points | MITM attacks and credential exposure |
| Inadequate Network Segmentation | Unauthorized access to internal resources |
| Limited Wireless Coverage & Capacity | Connectivity issues and insecure workarounds |
| Unmanaged Mobile Devices | Data exposure and malware infections |
| Inadequate BYOD Governance | Unauthorized access and data loss |
| Lost or Stolen Devices | Exposure of sensitive information |

## 08 // Proposed Security Architecture

```mermaid
flowchart TD
    A[Corporate Devices] --> D[WPA3-Enterprise / 802.1X]
    B[Managed BYOD Devices] --> D
    C[Guest Devices] --> E[Guest Wireless Network]

    D --> F[Network Access Controls]
    F --> G[Corporate VLAN]
    F --> H[BYOD VLAN]
    E --> I[Guest VLAN]

    G --> J[Firewall / IDS]
    H --> J
    I --> J

    J --> K[Authorized Internal Resources]
    J --> L[Internet Access]

    M[Mobile Device Management] -. Device Compliance .-> B
    J --> N[Security Monitoring]
```

The proposed architecture separates corporate, BYOD, and guest traffic through logical network segmentation and access control policies.

Access to internal resources is restricted according to device classification, authentication status, and organizational security requirements. Guest access is limited to authorized external services.

### Wireless Infrastructure

- WPA3-Enterprise with IEEE 802.1X authentication.
- VLAN-based network segmentation.
- Firewall and IDS rule management.
- Wireless site surveys and capacity planning.
- Access point firmware and security updates.
- Network activity monitoring and logging.

### Mobile Device Security

- Centralized Mobile Device Management (MDM).
- Device encryption and strong authentication.
- Remote wipe capabilities for authorized managed data.
- Approved applications and VPN clients.
- Endpoint protection and patch management.

### BYOD Governance

- Establish device security and compliance requirements.
- Restrict access from noncompliant devices.
- Implement centralized enrollment and device management.
- Define acceptable use and corporate data handling policies.
- Conduct recurring security awareness training.

## 09 // Proposed Technologies

| Technology | Application |
| :--- | :--- |
| WPA3-Enterprise | Wireless access security |
| IEEE 802.1X | Network access authentication |
| VLANs | Logical network segmentation |
| AES | Data encryption |
| Microsoft Intune / Jamf | Mobile device management |
| Ekahau / NetSpot | Wireless site surveys |
| Firewall / IDS | Network protection and monitoring |
| VPN | Secure remote access |
| TLS | Secure application communication |

These technologies represent proposed security controls and implementation options rather than deployed infrastructure.

## 10 // Mitigation Summary

| Finding or Risk | Recommended Control |
| :--- | :--- |
| Centralized Network Topology | Infrastructure redundancy |
| FTP Exposure | SFTP or FTPS |
| LDAP Exposure | LDAPS or StartTLS |
| Legacy Operating System | System migration and patch management |
| ICMP Connectivity Anomaly | Network and firewall configuration review |
| Cleartext HTTP | HTTPS with TLS |
| TCP ACK Anomaly | Traffic correlation and network monitoring |
| Wireless Access Risks | WPA3-Enterprise and 802.1X |
| Network Segmentation Risks | VLANs and access control policies |
| Unmanaged Mobile Devices | Centralized MDM and device compliance |
| BYOD Exposure | Enrollment, access restrictions, and governance |

## 11 // Implementation Strategy

```mermaid
flowchart LR
    A[Assess] --> B[Remediate]
    B --> C[Segment]
    C --> D[Secure]
    D --> E[Monitor]
    E --> F[Evaluate]
    F -. Continuous Improvement .-> A
```

1. Assess existing network infrastructure and wireless coverage.
2. Remediate exposed protocols and legacy operating systems.
3. Establish WLAN, BYOD, and acceptable use policies.
4. Configure wireless authentication and network segmentation.
5. Introduce centralized mobile device management.
6. Establish monitoring, logging, and patch management procedures.
7. Conduct recurring security assessments and user training.

## 12 // Assessment

The practical network assessment identified potential security weaknesses involving legacy infrastructure, exposed services, and unencrypted communication.

Prioritized remediation should focus on secure protocol adoption, operating system modernization, and improved network visibility.

The proposed wireless and mobile security architecture extends these defensive measures through centralized device management, strong authentication, network segmentation, and continuous monitoring.

Observed network traffic anomalies warrant further investigation but do not independently establish malicious activity or network compromise.

## 13 // Reference Frameworks & Standards

- NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment.
- NIST SP 800-153 — Wireless Local Area Network Security.
- NIST SP 800-124 Rev. 2 — Enterprise Mobile Device Security.
- NIST SP 800-46 Rev. 2 — Telework, Remote Access, and BYOD Security.
- IEEE 802.1X — Port-Based Network Access Control.
- Common Vulnerabilities and Exposures (CVE).
- Microsoft Product Lifecycle.

---

Conducted independently within a simulated academic environment.

Published material has been condensed to emphasize technical methodology, observed security findings, proposed architecture, and defensive recommendations.

Architecture diagrams represent conceptual designs rather than verified production implementations.

