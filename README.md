# Design and Simulation of Three Enterprise Network Topologies (30 Nodes Each)

A case study designing and simulating three enterprise network topologies in **Cisco Packet Tracer**, each with at least 30 nodes, covering VLANs, inter-VLAN routing, static routing, DHCP and a server farm.

---

## 1. Introduction

Enterprise networks need to be reliable, scalable and easy to manage. This case study builds three different multi-layer topologies (Campus LAN, Branch Office, and Multi-Layer Enterprise) and verifies each one through connectivity testing.

## 2. Objectives

- Design three unique network topologies with **30+ nodes** each.
- Use **3+ routers** and **6+ switches** in every design.
- Apply subnetted IPv4 addressing (IPv6 optional).
- Implement VLANs, inter-VLAN routing, static routing and DHCP.
- Verify connectivity with `ping`, `tracert`, `show ip interface brief` and `show vlan brief`.

## 3. Tools Used

| Item | Details |
|------|---------|
| Simulator | Cisco Packet Tracer *(add version)* |
| Project files | `Lab1.pka`, `Lab2.pka`, `Lab3.pka` |
| Verification commands | `ping`, `tracert`, `show ip interface brief`, `show vlan brief` |

## 4. Lab Overview

| | Lab 1: Campus LAN | Lab 2: Branch Office | Lab 3: Multi-Layer Enterprise |
|---|---|---|---|
| Routers | 2-3 | Main + branch routers | 3+ |
| Switches | 6 | 4-5 (min 6 per design requirement) | 8 |
| End devices | 20 PCs/servers | Remote workstations | PCs + server farm |
| Key features | VLAN segmentation, inter-VLAN routing | Static routing between sites | DHCP, central server farm |
| Total nodes | 30+ | 30+ | 30+ |

---

## 5. Lab 1: Campus LAN

**Design:** 2-3 routers, 6 switches, 20 PCs/servers. Departments are separated into VLANs, and a router (router-on-a-stick) handles inter-VLAN routing.

![Lab 1 Topology](images/lab1_topology.png)

**Addressing table**

| VLAN | Name | Subnet | Gateway |
|------|------|--------|---------|
| 10 | *(e.g., Admin)* | *(e.g., 192.168.10.0/24)* | *(e.g., 192.168.10.1)* |
| 20 | *(e.g., Students)* | *(e.g., 192.168.20.0/24)* | *(e.g., 192.168.20.1)* |
| 30 | *(e.g., Servers)* | *(e.g., 192.168.30.0/24)* | *(e.g., 192.168.30.1)* |

**Configuration summary:** *(VLANs created, trunk ports, sub-interfaces)*

**Verification:** ping results, `show vlan brief`, `show ip interface brief` screenshots in `images/lab1/`.

---

## 6. Lab 2: Branch Office Network

**Design:** Main router, branch routers, 4-5 switches (add more if needed to meet the 6-switch minimum), remote workstations. Sites are connected with **static routing**.

![Lab 2 Topology](images/lab2_topology.png)

**Addressing table**

| Site | Network | Subnet | Gateway |
|------|---------|--------|---------|
| Main office | *(add)* | *(add)* | *(add)* |
| Branch 1 | *(add)* | *(add)* | *(add)* |
| Branch 2 | *(add)* | *(add)* | *(add)* |
| WAN links | *(add)* | *(add /30)* | n/a |

**Configuration summary:** *(static route commands used, e.g., `ip route <network> <mask> <next-hop>`)*

**Verification:** ping and tracert between main office and branches, screenshots in `images/lab2/`.

---

## 7. Lab 3: Multi-Layer Enterprise Topology

**Design:** 3+ routers, 8 switches arranged in core/distribution/access layers, **DHCP** for end devices and a **server farm** for central management.

![Lab 3 Topology](images/lab3_topology.png)

**Addressing table**

| Segment | Subnet | Gateway | DHCP Pool |
|---------|--------|---------|-----------|
| Access LAN 1 | *(add)* | *(add)* | *(add)* |
| Access LAN 2 | *(add)* | *(add)* | *(add)* |
| Server farm | *(add)* | *(add)* | static |

**Configuration summary:** *(DHCP pools, server services such as DNS/HTTP/DHCP, routing)*

**Verification:** ping across all segments, tracert, DHCP lease screenshots in `images/lab3/`.

---

## 8. Verification Summary

| Test | Lab 1 | Lab 2 | Lab 3 |
|------|-------|-------|-------|
| Ping between all segments | Pass / Fail | Pass / Fail | Pass / Fail |
| Tracert path correct | Pass / Fail | Pass / Fail | Pass / Fail |
| `show ip interface brief` | Pass / Fail | Pass / Fail | Pass / Fail |
| `show vlan brief` | Pass / Fail | n/a | Pass / Fail |
| DHCP working | n/a | n/a | Pass / Fail |

## 9. Comparison and Analysis

| Aspect | Lab 1 | Lab 2 | Lab 3 |
|--------|-------|-------|-------|
| Scalability | | | |
| Complexity | | | |
| Fault tolerance | | | |
| Best used for | Campus / single site | Multi-site | Large enterprise |

*(Add short observations here.)*

## 10. Conclusion

*(Example, edit to match your work.)* Each topology suits a different need: the Campus LAN shows how VLANs segment traffic, the Branch Office design shows multi-site connectivity with static routing, and the Multi-Layer design provides the most scalable and manageable enterprise setup with DHCP and centralized servers.

## 11. Repository Structure

```
├── README.md
├── Lab1.pka
├── Lab2.pka
├── Lab3.pka
├── report/
│   └── Network_Report.pdf
└── images/
    ├── lab1_topology.png
    ├── lab2_topology.png
    ├── lab3_topology.png
    ├── lab1/   # ping, show vlan brief, show ip int brief screenshots
    ├── lab2/
    └── lab3/
```

## 12. How to Run

1. Install Cisco Packet Tracer.
2. Clone the repo: `git clone <your-repo-url>`
3. Open `Lab1.pka`, `Lab2.pka` or `Lab3.pka` in Packet Tracer.
4. Use the PCs' command prompts to run `ping` and `tracert`, and the router/switch CLI for `show` commands.

## 13. Author

**Name:** *(your name)*
**Course / Institution:** *(add)*
**Date:** December 2026
