# 🌐 Networking Fundamentals & Network+ Engineering Ledger

A high-fidelity technical repository documenting advanced network engineering, packet analysis, cryptographic transport schemas, and architectural routing configurations modeled after the CompTIA Network+ framework.

---

## 🛠️ Core Engineering & Protocol Vectors Demonstrated

This repository serves as a practical testing ground showcasing core competencies in network security engineering, packet forensics, and enterprise infrastructure management:

* **Packet Analysis & Traffic Forensics:** Dissecting frame encodings, tracking raw TCP/UDP hex socket streams, analyzing multi-way handshakes, and diagnosing network anomalies using protocol analyzers (`Wireshark`, `tshark`).
* **Advanced IP Subnetting & Variable Length Subnet Masking (VLSM):** Dynamic IP allocation, subnet boundary calculation, and CIDR prefix optimization to minimize broadcast domains and maximize IP utilization efficiency.
* **Routing & Switching Architecture:** Implementing and auditing core routing protocols (OSPF, BGP, RIPv2), configuring Virtual LANs (VLANs/802.1Q), spanning-tree loop prevention (STP), and layer 3 routing boundary behaviors.
* **Core Network Infrastructure Daemons:** Managing and auditing standard operational protocol structures including DNS zone records, DHCP scope leases, SSH access criteria, and diagnostic ICMP utilities.
* **Security & Network Hardening Vectors:** Developing perimeter access control lists (ACLs), implementing stateful firewalls, deploying secure virtual private networks (IPsec/SSL VPNs), and mitigating active protocol-level exploits (ARP spoofing, DHCP starvation).

---

## 📂 Repository Architecture

Notes are organised by the five CompTIA Network+ (N10-009) exam domains. Each file covers one exam objective, with study notes, command examples and a security angle showing how attackers abuse it and how to defend against it:

```text
Net-Fundamentals/
├── 01_OSI_and_TCP_Models/        # Domain 1: OSI & TCP/IP models, topologies, cloud, IPv4/IPv6, devices
├── 02_Network_Implementations/   # Domain 2: switching, wireless, advanced routing, physical installs
├── 03_Network_Operations/        # Domain 3: documentation, monitoring, DHCP, DNS, remote access, VPNs
├── 04_Network_Security/          # Domain 4: security concepts, network attacks, device hardening
├── 05_Network_Troubleshooting/   # Domain 5: troubleshooting method; cable, routing, wireless issues
└── 06_Troubleshooting_Tools/     # Domain 5 (obj. 5.5): device commands, CLI, hardware & software tools
