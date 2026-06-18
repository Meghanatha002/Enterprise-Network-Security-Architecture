# Enterprise Network Security Architecture

> **A secure multi-segment enterprise network designed and implemented using Cisco Packet Tracer, demonstrating enterprise-grade routing, switching, network segmentation, centralized authentication, secure administration, and layered security controls.**

---

## Enterprise Network Topology

![Enterprise Network Topology](screenshots/01-network-topology-overview.png.png)

---

# Project Overview

This repository showcases the design, implementation, and validation of a secure enterprise network that simulates a realistic corporate environment consisting of a Headquarters network, Branch Office, dedicated DMZ, and a simulated Internet Service Provider (ISP).

The project was developed to demonstrate how multiple networking and cybersecurity technologies work together within a unified enterprise infrastructure rather than as isolated configurations. It incorporates secure network segmentation, inter-VLAN routing, centralized authentication, secure device management, traffic filtering, network monitoring, and enterprise services while following defense-in-depth security principles.

Every component was implemented, tested, validated, and documented through practical configuration and verification exercises. The repository also includes a comprehensive **60+ page technical report**, Cisco Packet Tracer project files, device configurations, and validation screenshots.

---

# Quick Access

## Documentation

📄 **Enterprise Network Security Report (PDF)**

```
docs/Enterprise_Network_Security_Report.pdf
```

---

## Cisco Packet Tracer Project

📦 **Enterprise Network Security Architecture**

```
packet-tracer/Enterprise_Network_Security_Architecture.pkt
```

---

## Device Configurations

Cisco IOS running configurations for the primary network devices are available in:

```
configurations/
```

---

## Validation Screenshots

Configuration and validation evidence can be found in:

```
screenshots/
```

---

# Project Statistics

| Category              | Details |
|-----------------------|----------|
| Project Type          | Enterprise Network Security Architecture |
| Network Sites         | Headquarters, Branch Office, DMZ, ISP |
| Routers               | 4 |
| Switches              | 3 |
| VLANs                 | 5 |
| Enterprise Services   | DNS, HTTP, AAA/RADIUS, Syslog |
| Routing               | Router-on-a-Stick, Static Routing |
| Security Technologies | VLANs, ACLs, NAT/PAT, DMZ, AAA, SSH, Syslog |
| Documentation         | 60+ Page Technical Report |
| Validation            | End-to-End Functional & Security Testing |

---

# Key Features

### Enterprise Networking

- Multi-site enterprise network architecture
- VLAN-based network segmentation
- IEEE 802.1Q trunking
- Router-on-a-Stick inter-VLAN routing
- Static routing between enterprise locations
- Headquarters and Branch Office connectivity

### Network Security

- Access Control Lists (ACLs)
- Network Address Translation (NAT/PAT)
- Dedicated Demilitarized Zone (DMZ)
- Defense-in-Depth architecture
- Secure network segmentation

### Identity & Access Management

- AAA authentication
- RADIUS integration
- Secure Shell (SSH) administration

### Enterprise Services

- DNS Server
- HTTP Web Server
- Centralized Syslog Logging

### Validation

- Functional testing
- Security validation
- Connectivity verification
- Access control validation
- End-to-end enterprise testing

---

# Validation Gallery

The following screenshots demonstrate successful implementation and validation of the major networking and security components.

## Enterprise Topology

![Enterprise Topology](screenshots/01-network-topology-overview.png.png)

---

## VLAN Segmentation

![VLAN Validation](screenshots/02-vlan-segmentation-validation.png.png)

---

## Access Control Lists

![ACL Validation](screenshots/05-fw-rtr-acl-validation.png.png)

---

## Network Address Translation (NAT/PAT)

![NAT Validation](screenshots/07-nat-pat-translations.png.png)

---

## AAA Authentication

![AAA Validation](screenshots/08-aaa-users-radius-clients-configuration.png.png)

---

## Centralized Syslog Logging

![Syslog Validation](screenshots/10-centralized-syslog-monitoring.png.png)

---

## Web Server Validation

![Web Server](screenshots/13-web-server-access-validation.png.png)

---

# Enterprise Architecture

The enterprise network is divided into four logical zones:

- Headquarters Network
- Branch Office
- Dedicated DMZ
- Simulated ISP

The Headquarters network is segmented into multiple VLANs representing different organizational departments. Inter-VLAN communication is performed through Router-on-a-Stick architecture on the Firewall Router, while security policies are enforced using Access Control Lists (ACLs).

Enterprise services including DNS, Web, AAA, and Syslog are isolated within a dedicated DMZ to improve security and reduce the attack surface. Internal users access these services through controlled network paths, while administrative access is secured using centralized AAA authentication and encrypted SSH management.

Branch office connectivity is established through static routing, enabling secure communication between remote and headquarters networks while maintaining network segmentation and policy enforcement.

---

# Technologies & Tools

| Category                     | Technologies |
|------------------------------|--------------|
| Network Infrastructure       | Cisco Packet Tracer, Cisco IOS |
| Routing                      | Static Routing, Router-on-a-Stick |
| Switching                    | VLANs, IEEE 802.1Q Trunking |
| Network Security             | Access Control Lists (ACLs), NAT/PAT, DMZ |
| Identity & Access Management | AAA, RADIUS, SSH |
| Monitoring & Logging         | Syslog |
| Enterprise Services          | DNS, HTTP |
| Documentation                | Microsoft Word, GitHub |

---

# Security Controls

The enterprise network implements multiple layers of security to protect infrastructure, services, and user access.

| Security Control            | Purpose |
|-----------------------------|---------|
| VLAN Segmentation           | Isolates departments into separate broadcast domains |
| Access Control Lists (ACLs) | Restricts unauthorized communication between VLANs and network zones |
| NAT/PAT                     | Enables secure Internet connectivity using private IP addressing |
| Dedicated DMZ               | Separates enterprise services from internal users |
| AAA / RADIUS                | Centralized administrator authentication |
| Secure Shell (SSH)          | Encrypted remote administration |
| Syslog                      | Centralized logging and monitoring |
| Static Routing              | Controlled communication between enterprise locations |

---

# Validation Summary

Every major component of the network was validated through practical configuration and functional testing.

| Validation                 | Status |
|----------------------------|:------:|
| VLAN Segmentation          | ✅ |
| Inter-VLAN Routing         | ✅ |
| Static Routing             | ✅ |
| ACL Enforcement            | ✅ |
| NAT/PAT                    | ✅ |
| DNS Resolution             | ✅ |
| HTTP Web Server            | ✅ |
| AAA Authentication         | ✅ |
| SSH Administration         | ✅ |
| Syslog Logging             | ✅ |
| Branch Office Connectivity | ✅ |

The validation process included connectivity testing, routing verification, ACL enforcement, NAT translation, DNS resolution, centralized authentication, secure remote management, and logging verification to ensure the network operated as designed.

---

# Skills Demonstrated

This project demonstrates hands-on implementation of enterprise networking and cybersecurity concepts commonly used within production environments.

### Enterprise Networking

- Enterprise Network Architecture
- VLAN Design & Segmentation
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Static Routing
- IP Addressing & Subnetting
- Branch Office Connectivity

### Network Security

- Access Control Lists (ACLs)
- Network Address Translation (NAT/PAT)
- Defense-in-Depth
- Demilitarized Zone (DMZ)
- Secure Network Segmentation

### Identity & Access Management

- AAA Authentication
- RADIUS Integration
- Secure Shell (SSH)

### Infrastructure Services

- DNS
- HTTP
- Centralized Syslog Logging

### Professional Skills

- Enterprise Infrastructure Design
- Security Architecture
- Infrastructure Troubleshooting
- Network Validation & Testing
- Technical Documentation
- Security Policy Implementation

---

# Documentation

A complete **60+ page technical report** accompanies this repository and documents the project from initial planning through final validation.

The documentation includes:

- Executive Summary
- Network Requirements
- Enterprise Architecture
- IP Addressing Plan
- VLAN Design
- Routing Implementation
- Security Architecture
- DMZ Design
- NAT/PAT Configuration
- AAA & RADIUS Configuration
- SSH Configuration
- Syslog Configuration
- Validation Methodology
- Testing Results
- Troubleshooting Process
- Lessons Learned
- Future Improvements

The report is intended to provide a complete technical reference for the project while documenting the engineering decisions and implementation methodology.

---

# Why This Project Stands Out

Unlike a basic networking lab, this project was developed as a complete enterprise infrastructure simulation rather than a collection of isolated networking exercises.

Key characteristics include:

- Realistic multi-site enterprise topology
- Layered security architecture
- Secure administrative access
- Centralized authentication
- Dedicated DMZ for enterprise services
- End-to-end validation and testing
- Comprehensive technical documentation
- Organized project repository including Packet Tracer files, Cisco IOS configurations, and validation evidence

The objective was not simply to configure networking technologies, but to demonstrate how multiple technologies integrate to create a secure and manageable enterprise network.

---

# Future Enhancements

Potential future improvements include:

- Dynamic Routing using OSPF
- IPSec Site-to-Site VPN
- Zone-Based Firewall (ZBFW)
- Intrusion Detection / Prevention System (IDS/IPS)
- SIEM integration using Splunk or Elastic Stack
- High Availability (HSRP/VRRP)
- SNMP-based Infrastructure Monitoring
- Network Automation using Python and Ansible

---

# About the Author

## Meghanath Reddy

Master of Science in Cybersecurity  
**University of North Carolina at Charlotte**

### Certifications

- Cisco Certified Network Associate (CCNA)
- CompTIA Security+

### Professional Experience

- Network & Security Engineer
- Graduate Teaching Assistant – Penetration Testing

My interests include Enterprise Networking, Network Security, Cloud Infrastructure, Infrastructure Automation, and Cybersecurity. I enjoy designing secure, scalable, and resilient network architectures while applying industry best practices to solve real-world infrastructure challenges.

---

# Connect

**LinkedIn**

https://www.linkedin.com/in/meghanatha-reddy-p/

**GitHub**

https://github.com/Meghanatha002

---

# License

This project is licensed under the **MIT License**.

You are welcome to use this repository for learning and educational purposes. If you found this project useful, consider giving the repository a ⭐.

---

## Acknowledgements

This project was developed as part of my professional cybersecurity portfolio to demonstrate practical enterprise networking and security skills. It reflects the application of networking fundamentals, security best practices, structured validation, and comprehensive technical documentation in a realistic enterprise environment.

---

**Thank you for visiting this repository. Feedback, suggestions, and professional connections are always welcome.**
