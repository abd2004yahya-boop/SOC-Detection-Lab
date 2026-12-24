# SOC Detection Lab

A hands-on Security Operations Center (SOC) detection and network monitoring lab built to explore security monitoring, network traffic analysis, and alert investigation.

## Project Overview

This project demonstrates a simulated SOC environment using Suricata IDS, EveBox, Wireshark, and OWASP Juice Shop.

The lab focuses on generating network traffic, monitoring HTTP communications, identifying suspicious activity patterns, and investigating security alerts.

> **Disclaimer:** This is an isolated educational lab. Detection alerts indicate suspicious patterns and do not confirm successful exploitation or compromise.

## Lab Architecture

| Component | Purpose |
|---|---|
| Kali Linux | Traffic generation and network analysis |
| Ubuntu Server | Hosts the lab services |
| Suricata IDS | Network intrusion detection |
| EveBox | Security alert monitoring and investigation |
| Wireshark | Packet capture and traffic analysis |
| OWASP Juice Shop | Intentionally vulnerable web application |

## Tools & Technologies

- Suricata IDS 7.0.3
- EveBox
- Wireshark
- OWASP Juice Shop
- Docker
- Kali Linux
- Ubuntu Server
- Custom Suricata Rules

## Detection Use Cases

Custom Suricata rules were created to identify suspicious web activity patterns, including:

- SQL Injection attempts
- Cross-Site Scripting (XSS)
- Directory Traversal
- Login Brute-Force patterns
- NoSQL Injection
- API Reconnaissance

Additional monitoring included suspicious scanning activity, service connection attempts, and Log4Shell-related patterns.

## Network Traffic Analysis

Wireshark was used to inspect traffic between the Kali Linux machine and the Juice Shop application.

Analysis included:

- HTTP requests and responses
- TCP connection initiation
- Traffic involving TCP port 3000
- Packet-level inspection

## Repository Structure

```text
SOC-Detection-Lab/
├── captures/
├── evidence/
│   ├── evebox/
│   ├── suricata/
│   └── wireshark/
├── samples/
├── suricata/
└── README.md
```

## Skills Demonstrated

- Security Event Monitoring
- IDS Alert Analysis
- Network Traffic Analysis
- Custom Detection Rule Development
- HTTP Traffic Inspection
- Basic Security Investigation
- SOC Lab Configuration

## Future Improvements

- Integrate Wazuh SIEM.
- Improve detection rule accuracy.
- Investigate and document false positives.
- Expand detection coverage.

---

**Project Type:** Educational SOC Detection Lab  
**Focus:** Network Security Monitoring & Threat Detection
