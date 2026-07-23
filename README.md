# Secure Multi-Campus University Network

An enterprise-grade, five-campus university network design and simulation, built entirely in Cisco Packet Tracer for a Computer Networks course semester project.

**Author:** Muzaker Khan

## Overview

This project models a secure network infrastructure for a fictional multi-campus university ("Air University") spanning five geographically distributed campuses — **E9** (primary hub), **H11**, **Karachi**, **Kamra**, and **Multan** — all interconnected through a central Core Router that also provides ISP connectivity.

The E9 campus acts as the primary hub with eight distinct blocks (C, A, B, NCSA, FMC, IAAA, LTC, and a dedicated Management block), each serving specific academic and administrative functions across multiple floors, with roughly 200+ end devices, servers, and wireless access points modeled in total.

## Key Features

- **Three-tier hierarchical design** — Core, Distribution, and Access layers
- **Role-based Access Control Lists (ACLs)** enforced at Layer-3 switches, controlling inter-VLAN and inter-campus communication by user role (Labs, Rooms, Faculty, Unknown/WiFi) rather than physical location
- **Fully isolated Management network** (separate address space, protected by a stateful `established`-based ACL so management can reach anything, but nothing can reach management)
- **VLAN segmentation** with a consistent VLAN scheme (10/20/30/40/50/60) repeated across every block and campus
- **Distributed DHCP** per block with a **centralized DNS** server in the DMZ
- **DMZ** hosting DNS, Email, Web, and FTP servers, accessible campus-wide
- **Hierarchical /8-per-campus, octet-based addressing scheme** designed for easy scaling
- Static routing with route summarization at the core, plus a dynamic OSPF variant for comparison

## Repository Structure

```
secure-multi-campus-university-network/
├── docs/
│   └── Secure_MultiCampus_University_Network_Report.pdf   # Full project report
├── packet-tracer/
│   └── Secure_MultiCampus_University_Network.pkt          # Cisco Packet Tracer network file
└── README.md
```

## Report Contents

The full report (`docs/`) covers:

1. Network architecture (logical & physical topology, hierarchical design)
2. IP addressing and subnetting scheme
3. Routing configuration (static routing + OSPF)
4. VLAN design and implementation
5. DHCP and DNS configuration
6. Security implementation (ACLs, access control matrix, management network protection)
7. Network services (DMZ, wireless, internet connectivity)
8. Physical infrastructure details per block/campus
9. Sample device configurations (L3 switch, distribution router, core router)
10. Testing and validation (connectivity, security, DHCP, and routing tests)
11. Design challenges, solutions, and best practices applied

## Tool Requirements

To open and explore the network topology, you'll need **[Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer)** (free with a Cisco Networking Academy / NetAcad account).

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
