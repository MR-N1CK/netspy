<p align="center"><img src="docs/cover.svg" alt="NetSpy network traffic telemetry cover" width="100%"></p>

**Visual guide:** The cover is an editorial project graphic. The packet pipeline below explains the workflow. A new real traffic demo will be added when fresh footage is available.

# 🔍 NetSpy — Network Traffic Analyzer & Protocol Telemetry Suite

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Protocols](https://img.shields.io/badge/Protocols-DNS%20%7C%20TLS%20SNI%20%7C%20QUIC%20%7C%20JA3%2FJA4-4285F4?style=for-the-badge)](#core-capabilities)
[![Platform](https://img.shields.io/badge/Platform-Kali%20Linux%20%7C%20Linux-E95420?style=for-the-badge&logo=linux&logoColor=white)](https://kernel.org)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

> [!NOTE]
> **Repository Scope:** This repository hosts the **architecture, capabilities, telemetry previews, and documentation showcase** for **NetSpy v3**. Source code is maintained privately for authorized network assessment and security research.

**NetSpy** is a modular Python network traffic analyzer and subnet discovery suite engineered for **authorized network vulnerability assessments, protocol visibility audits, and defensive traffic analysis**. It correlates **DNS, Passive DNS, HTTP, TLS ClientHello SNI, X.509 certificates, and QUIC/HTTP3** metadata alongside **JA3/JA4 TLS fingerprinting** and heuristic port-scan detection.

---

## ⚡ Core Capabilities

- **Multi-Source Protocol Parsing:** Extracts domain and service telemetry from cleartext DNS, Passive DNS, HTTP Host headers, TLS ClientHello SNI extensions, X.509 certificate subjects, and QUIC Initial packets.
- **JA3 & JA4 TLS Fingerprinting:** Computes client/server TLS fingerprints to classify automated clients, browsers, and anomalous non-standard TLS stacks during security assessments.
- **Authorized Subnet Discovery:** Performs ARP, ICMP, and TCP service sweeps across local lab segments to map active hosts, gateway roles, and open service profiles.
- **Heuristic Anomaly Detection:** Flags rapid SYN sweeps, half-open connection bursts, and abnormal DNS/domain frequency spikes in real time.
- **Forensic Session Persistence:** Exports structured session telemetry to `.pcap` and SQLite/JSON reports for post-assessment review and documentation.

---

## 🏗️ Packet Analysis Pipeline

```mermaid
flowchart TD
    NIC["Authorized Lab Interface (Passive / Lab Tap)"] --> CAP["Raw Socket & Scapy Packet Capture"]
    CAP --> L2L4["Ethernet / IPv4 / TCP / UDP Dissector"]
    L2L4 --> DNS_P["DNS & Passive DNS Extractor"]
    L2L4 --> TLS_P["TLS SNI, X.509 & JA3/JA4 Fingerprinter"]
    L2L4 --> QUIC_P["QUIC / HTTP3 Metadata Parser"]
    DNS_P --> CORR["Host & Service Correlation Engine"]
    TLS_P --> CORR
    QUIC_P --> CORR
    CORR --> HUD["Real-Time Console Telemetry HUD"]
    CORR --> STORE["PCAP + SQLite / JSON Assessment Report"]
```

---

## Evidence Walkthrough

A future capture will follow one authorized lab session from packet ingestion through DNS/TLS attribution to the final summary. It will identify the interface, filters, and observed output in readable frames.

---

## ⚖️ Legal & Authorized Use Notice

**NetSpy** is developed strictly for **authorized network vulnerability assessments, defensive traffic monitoring, and controlled lab environments** owned or explicitly authorized in writing.

**Author:** Prince Gaur ([LinkedIn](https://www.linkedin.com/in/mr-n1ck/) · [GitHub](https://github.com/Mr-N1ck))
