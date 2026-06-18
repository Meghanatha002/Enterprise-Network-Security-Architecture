# Enterprise Network Security Architecture

> **A secure multi-segment enterprise network designed and implemented using Cisco Packet Tracer, featuring VLAN segmentation, inter-VLAN routing, ACL-based traffic control, NAT/PAT, DMZ architecture, AAA/RADIUS authentication, SSH, centralized Syslog logging, DNS services, and comprehensive security validation.**

---

## Network Topology

> 
<img width="1342" height="1010" alt="01-network-topology-overview png" src="https://github.com/user-attachments/assets/a83ac869-ffe5-4345-807e-a7f2b5c7920b" />

---

## Project Overview

This project demonstrates the design, implementation, and validation of a secure enterprise network based on industry-standard networking and cybersecurity practices. The network simulates a real-world enterprise environment consisting of a Headquarters network, Branch Office, DMZ, and simulated ISP, while implementing multiple layers of security to protect organizational resources.

The project was designed with a strong emphasis on **network segmentation, secure administration, centralized authentication, service isolation, access control, and monitoring**. Rather than implementing networking technologies independently, each component was integrated into a unified enterprise architecture following a defense-in-depth security approach.

A comprehensive **60+ page technical report** documenting the design decisions, implementation process, validation methodology, and security analysis is included in this repository.

---

---

# Project Statistics

| Metric                  | Details 
|-------------------------|-----------------------------------------
| Project Type            | Enterprise Network Security Architecture 
| Network Sites           | Headquarters, Branch Office, DMZ, ISP 
| Routers                 | 4 
| Switches                | 3 
| VLANs                   | 5 (Admin, HR, IT, Guest, Management) 
| Enterprise Services     | DNS, Web, AAA/RADIUS, Syslog 
| Routing                 | Router-on-a-Stick, Static Routing 
| Security Technologies   | ACLs, NAT/PAT, DMZ, AAA, SSH, Syslog 
| Documentation           | 60+ Page Technical Report 
| Validation              | End-to-End Functional & Security Testing 

# Key Features

- VLAN Segmentation
- Router-on-a-Stick Inter-VLAN Routing
- Static Routing
- Access Control Lists (ACLs)
- Network Address Translation (NAT/PAT)
- Dedicated DMZ Architecture
- AAA / RADIUS Authentication
- Secure Shell (SSH) Administration
- Centralized Syslog Logging
- DNS Services
- HTTP Web Server
- Branch Office Connectivity
- Management VLAN
- Enterprise Security Validation
- Comprehensive Technical Documentation

---

# Enterprise Architecture

The simulated enterprise consists of four primary network zones:

- Headquarters Network
- Branch Office
- Demilitarized Zone (DMZ)
- Simulated Internet Service Provider (ISP)

The Headquarters network is logically segmented into multiple departments using VLANs. Inter-VLAN communication is controlled through a dedicated Firewall Router implementing ACL-based security policies. Shared enterprise services such as DNS, Web, AAA, and Syslog are hosted inside a dedicated DMZ to isolate critical infrastructure from end-user networks.

Branch office connectivity is established through static routing, while NAT/PAT enables internal users to securely communicate with external networks. Administrative access is protected through centralized AAA authentication and encrypted SSH management.

---

# Technologies & Tools
| Category                 | Technologies 
|--------------------------|------------------------------------
| Network Infrastructure   | Cisco Packet Tracer, Cisco IOS 
| Routing                  | Static Routing, Router-on-a-Stick 
| Switching                | VLANs, IEEE 802.1Q Trunking 
| Network Security         | ACLs, NAT/PAT, DMZ 
| Identity & Access        | AAA, RADIUS, SSH 
| Monitoring               | Syslog 
| Network Services         | DNS, HTTP 
| Documentation            | Microsoft Word, GitHub 


---

# Security Controls

| Security Control     | Purpose 
|----------------------|-----------------------------------------------------------------
| VLAN Segmentation    | Separates departments into isolated broadcast domains 
| ACLs                 | Restricts unauthorized communication between network segments 
| NAT/PAT              | Provides secure Internet connectivity using private addressing 
| DMZ                  | Isolates enterprise services from internal user networks 
| AAA / RADIUS         | Centralized administrator authentication 
| SSH                  | Secure remote device management 
| Syslog               | Centralized logging and monitoring 
| Management VLAN      | Dedicated infrastructure management network 

---

# Validation Summary

The enterprise network was successfully validated through functional and security testing.

| Validation         | Status 
|--------------------|--------
| VLAN Segmentation  | ✅ 
| Inter-VLAN Routing | ✅ 
| Static Routing     | ✅ 
| ACL Enforcement    | ✅ 
| NAT/PAT            | ✅ 
| DNS Resolution     | ✅ 
| Web Server Access  | ✅ 
| AAA Authentication | ✅ 
| SSH Login          | ✅ 
| Syslog Logging     | ✅ 
| Branch Connectivity| ✅ 

---

# Skills Demonstrated

This project demonstrates practical implementation and validation of enterprise networking and cybersecurity concepts commonly used in production environments.

### Networking
- Enterprise Network Design
- VLAN Segmentation
- IEEE 802.1Q Trunking
- Inter-VLAN Routing (Router-on-a-Stick)
- Static Routing
- IP Addressing & Subnetting
- Branch Office Connectivity

### Network Security
- Access Control Lists (ACLs)
- Network Address Translation (NAT/PAT)
- Demilitarized Zone (DMZ) Design
- Network Segmentation
- Defense-in-Depth Architecture

### Infrastructure Management
- AAA / RADIUS Authentication
- Secure Shell (SSH)
- Centralized Syslog Logging
- DNS Services
- HTTP Web Services

### Professional Skills
- Enterprise Network Architecture
- Security Policy Implementation
- Infrastructure Troubleshooting
- Network Validation & Testing
- Technical Documentation
- Security-Focused Design


---

# Repository Structure

```text
Enterprise-Network-Security-Architecture/
│
├── docs/
│   ├── Enterprise_Network_Security_Report.pdf
│   └── Enterprise_Network_Security_Report.docx
│
├── packet-tracer/
│   └── Enterprise_Network_Security_Architecture.pkt
│
├── screenshots/
│   ├── Network Topology
│   ├── VLAN Validation
│   ├── Routing Validation
│   ├── ACL Validation
│   ├── NAT Validation
│   ├── AAA Validation
│   ├── SSH Validation
│   ├── Syslog Validation
│   ├── DNS Validation
│   └── Web Server Validation
│
├── diagrams/
│   └── Enterprise Network Topology
│
├── configurations/
│   ├── FW-RTR Configuration
│   ├── CORE-SW Configuration
│   ├── HQ-EDGE Configuration
│   └── BRANCH-RTR Configuration
│
├── README.md
└── LICENSE
```


---

# Documentation

A comprehensive technical report is included with this project, providing detailed documentation of the complete design, implementation, and validation process.

The report includes:

- Executive Summary
- Enterprise Network Architecture
- IP Addressing & VLAN Design
- Routing Architecture
- DMZ Design
- Access Control Strategy
- NAT/PAT Implementation
- AAA / RADIUS Authentication
- SSH Configuration
- Centralized Syslog Logging
- Security Validation & Testing
- Results Analysis
- Troubleshooting & Lessons Learned
- Future Enhancements

📄 **Report Location**

```
docs/
└── Enterprise_Network_Security_Report.pdf
```


---

# Future Enhancements

Although the current implementation successfully meets the project objectives, the architecture has been designed with scalability in mind. Future enhancements may include:

- Dynamic Routing using OSPF
- IPSec Site-to-Site VPN for secure branch connectivity
- Zone-Based Firewall (ZBFW)
- Multi-Factor Authentication (MFA) for administrative access
- SIEM integration using Splunk or the Elastic Stack
- Intrusion Detection / Prevention Systems (IDS/IPS)
- Network redundancy and high availability
- Infrastructure monitoring using SNMP and NetFlow
- Software-Defined Networking (SDN) integration

These enhancements would further improve scalability, resiliency, and security while aligning the architecture with modern enterprise networking practices.

---

The report serves as a complete technical reference for the project and documents the engineering decisions, implementation process, validation methodology, and security considerations in detail.


# Project Outcomes

This project successfully demonstrates the practical implementation of enterprise networking and cybersecurity concepts within a realistic multi-site environment.

### Successfully Implemented

- Multi-VLAN Enterprise Network
- Secure Inter-VLAN Routing
- Layered Network Segmentation
- ACL-Based Traffic Filtering
- NAT/PAT for External Connectivity
- Dedicated DMZ for Enterprise Services
- Centralized AAA/RADIUS Authentication
- Secure SSH Administration
- Centralized Syslog Logging
- Enterprise DNS & Web Services
- Branch Office Connectivity
- Comprehensive Functional and Security Validation

The project combines networking, security, infrastructure management, and technical documentation into a single enterprise solution representative of real-world deployment practices.

---

---

# About the Author

**Meghanath Reddy**

Master of Science in Cybersecurity  
University of North Carolina at Charlotte

I am passionate about designing secure, scalable, and resilient network infrastructures while applying cybersecurity best practices to enterprise environments. My interests include Network Engineering, Network Security, Cloud Infrastructure, Cybersecurity, and Infrastructure Automation.

---

# Connect With Me

- **LinkedIn:** *(https://www.linkedin.com/in/meghanatha-reddy-p/)*
- **GitHub:** *(Add your GitHub profile URL here)*

---

# License

This project is licensed under the **MIT License**.

See the `LICENSE` file for additional information.

---


