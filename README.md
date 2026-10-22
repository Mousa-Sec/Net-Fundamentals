# Networking Fundamentals: CompTIA Network+ Study Notes

The notes I wrote while preparing for CompTIA Network+ (N10-009), which I passed in June 2026. They cover all five exam domains, and each topic includes a security angle: how attackers abuse it and how to defend against it.

---

## What's covered

* **Models and addressing:** the OSI and TCP/IP models, encapsulation, ports, IPv4 and IPv6, subnetting with VLSM and CIDR, and SLAAC.
* **Switching and routing:** VLANs and 802.1Q trunking, spanning tree (STP), and routing protocols such as OSPF and BGP.
* **Network services:** DHCP (the DORA process), DNS and record types, time protocols, remote access and VPNs.
* **Operations:** documentation, monitoring, configuration and life-cycle management, and high availability.
* **Security:** common network attacks such as ARP poisoning, MAC flooding, SYN floods and DHCP starvation, and the controls that stop them (ACLs, firewalls, device hardening).
* **Troubleshooting:** the CompTIA troubleshooting method; cable, interface, switching, routing, wireless and performance issues; and the tools for each, from `ping` and `traceroute` to Wireshark.

---

## Repository layout

Notes are organised by the five CompTIA Network+ (N10-009) exam domains. Each file covers one exam objective, with study notes, command examples and a security angle:

```text
Net-Fundamentals/
├── 01_OSI_and_TCP_Models/        # Domain 1: OSI & TCP/IP models, topologies, cloud, IPv4/IPv6, devices
├── 02_Network_Implementations/   # Domain 2: switching, wireless, advanced routing, physical installs
├── 03_Network_Operations/        # Domain 3: documentation, monitoring, DHCP, DNS, remote access, VPNs
├── 04_Network_Security/          # Domain 4: security concepts, network attacks, device hardening
├── 05_Network_Troubleshooting/   # Domain 5: troubleshooting method; cable, routing, wireless issues
└── 06_Troubleshooting_Tools/     # Domain 5 (obj. 5.5): device commands, CLI, hardware & software tools
```

`ROADMAP.md` maps the folders to the official exam objectives.
