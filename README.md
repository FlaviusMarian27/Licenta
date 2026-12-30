# Design, Implementation and Automation of an Enterprise Network in GNS3

> Bachelor's thesis project (working title) · Marian Flavius-Andrei

## About

This project builds the complete network of a medium-sized company in **GNS3**, treated as a **product delivered to a client**: design, implementation, hardening and administration. Network configuration and administration are automated with a **Python** application.

The topology is designed from scratch. It started from the network built during a summer internship, but the design here is far more complex: multiple buildings, a remote production site, two Internet providers, redundancy, per-department segmentation and management services.

## Project documents

| Stage | Document | Contents |
|---|---|---|
| 1 | [Etapa1-Topologie.pdf](Etape/Etapa1-Topologie.pdf) | Scenario, architecture, topology and design decisions |
| 2 | [Etapa2-Adresare-VLAN.pdf](Etape/Etapa2-Adresare-VLAN.pdf) | Changes since stage 1, address ranges, VLANs, VLSM, link addressing |
| 3 | [Etapa3-Configurare-Cladirea-C.pdf](Etape/Etapa3-Configurare-Cladirea-C.pdf) | Building C: base configuration, SSH, VLANs, trunk, tests |
| 4 | [Etapa4-Configurare-Cladirea-B.pdf](Etape/Etapa4-Configurare-Cladirea-B.pdf) | Building B: base configuration, SSH, VLANs, tests |
| 5 | [Etapa5-Configurare-Cladirea-A.pdf](Etape/Etapa5-Configurare-Cladirea-A.pdf) | Building A: EtherChannel, Rapid PVST+, trunks, servers, IT/R&D, tests |
| 6 | [Etapa6-Configurare-Hala-D.pdf](Etape/Etapa6-Configurare-Hala-D.pdf) | Hall D: router-on-a-stick, VLANs, tests, troubleshooting |
| 7 | [Etapa7-Rutare-Campus.pdf](Etape/Etapa7-Rutare-Campus.pdf) | Campus routing: SVIs, HSRP, routed links, multi-area OSPF, failover tests |
| 8 | [Etapa8-Iesire-Internet.pdf](Etape/Etapa8-Iesire-Internet.pdf) | Internet edge: ISPs, default route with IP SLA, NAT/PAT, DMZ, ISP failover test |
| 9 | [Etapa9-VPN-Hala-NOC.pdf](Etape/Etapa9-VPN-Hala-NOC.pdf) | Hall D and NOC: dual-ISP Internet, GRE over IPsec (IKEv2), OSPF over VPN, failover tests |

## Scenario

The company (fictional, name TBD) is an **automotive supplier** with a headquarters campus of three buildings and a remote production hall. The network was designed and is maintained by an external **integrator**, who manages it remotely from its own NOC.

| Zone | Location | Contents |
|---|---|---|
| **Building A** (technical HQ) | HQ campus | Network core, servers, DMZ, Internet edge, IT, R&D |
| **Building B** (administrative) | HQ campus | Management, HR, Finance, Sales, kitchen (IoT) |
| **Building C** | HQ campus | Quality, Guest (visitors) |
| **Hall D** | Remote site (Deva) | Production, Logistics, OT devices (PLCs, HMI) |
| **Admin (NOC)** | Integrator's office | Remote network administration via VPN |
| **ISP1, ISP2** | Providers | Two simulated Internet providers, connected to each other |

## Architecture

- **Hierarchical campus:** Building A hosts a redundant *collapsed core* (two L3 switches with EtherChannel and HSRP). Buildings B and C each have an L3 distribution switch connected to **both** core switches over routed links (OSPF).
- **Each department has its own VLAN and subnet.** Inter-department traffic is routed on the L3 switches and controlled with ACLs.
- **Risk-based access layer:** zones with a security role (servers, IT/R&D, Guest) use Cisco access switches with full L2 security; low-risk office zones use simple switches with one VLAN per switch, to save resources.
- **Dual-homed Internet access:** the HQ, Hall D and the NOC are each connected to **both** providers, with a backup route that takes over if ISP1 fails.
- **Two edge routers at the HQ:** R-EDGE1 (ISP1, primary) and R-EDGE2 (ISP2, backup), each connected to both core switches. They handle NAT/PAT, static NAT for the DMZ and perimeter filtering. The HQ keeps its Internet access if any single provider, edge router or core switch fails.
- **DMZ:** the public web server sits behind SW-DMZ, reachable from both edge routers, with an HSRP gateway.
- **Hall D** has its own router, using *router-on-a-stick* for inter-VLAN routing, and an isolated OT network.
- **Remote sites** (Hall D, Admin NOC) reach the headquarters over VPN tunnels.
- **Real Internet access** (GNS3 NAT node) is attached only to the NOC development station, for installing packages. It is a lab tool, not part of the designed network.

## Current topology

![Current topology](topologieCurenta.png)

### Devices

| Role | Platform | Count |
|---|---|---|
| Routers (R-EDGE1, R-EDGE2, R-HALA-D, R-ADMIN, ISP1, ISP2) | Cisco IOSv 15.9(3)M6 | 6 |
| Managed switches (core, distribution, servers, IT/R&D, Guest) | Cisco IOSvL2 15.2 | 7 |
| Simple switches (office departments, Quality, Hall D, DMZ) | GNS3 Ethernet switch | 11 |
| Servers (SRV-DNS, SRV-LOG, SRV-MGMT, SRV-FILE, WEB-DMZ) | Docker `debian:bookworm` | 5 |
| Full Linux hosts (ADMIN-IT, NOC-PC1) | Debian 12.6 (QEMU) | 2 |
| End hosts (PCs, laptops, printers, IoT, PLCs, HMI, test bench) | VPCS | 32 |
| Real Internet access (lab tool) | GNS3 NAT node | 1 |

Measured before ISP2 and R-EDGE2 were added, the full lab used about **half of 16 GB RAM** and under 10% CPU.

## Addressing plan

Full details (gateways, DHCP pools, link and public addresses) are in the [stage 2 document](Etape/Etapa2-Adresare-VLAN.pdf).

Internal addresses follow **`10.<building>.<VLAN>.<host>`**: for example, `10.2.22.15` is Building B, VLAN 22 (Finance), host 15.

### Address ranges

| Block | Used for |
|---|---|
| `10.1.0.0/16` | Building A |
| `10.2.0.0/16` | Building B |
| `10.3.0.0/16` | Building C |
| `10.4.0.0/16` | Hall D (Deva) |
| `10.5.0.0/16` | NOC |
| `10.99.0.0/16` | Management (VLAN 99), one /27 per building |
| `172.16.0.0/24` | DMZ |
| `10.254.0.0/24` | VPN tunnels (/30) |
| `10.255.0.0/24` | Routed links between devices (/30) |
| `10.255.255.0/24` | Loopbacks (/32, OSPF router IDs) |
| `203.0.113.0/24` | ISP1 public space (RFC 5737) |
| `198.51.100.0/24` | ISP2 public space (RFC 5737) |
| `192.0.2.0/24` | "Internet": ISP1 ↔ ISP2 link and INTERNET-USER (RFC 5737) |

### VLANs and subnets (VLSM)

The first digit of a VLAN ID is the building (1x = A, 2x = B, 3x = C, 4x = D). VLANs end at each building's L3 device; only routed traffic crosses between buildings.

| VLAN | Name | Building | Est. devices | Subnet | Gateway |
|---|---|---|---|---|---|
| 10 | SERVERE | A | 8 | `10.1.10.0/28` | `.1` (HSRP) |
| 11 | IT | A | 10 | `10.1.11.0/28` | `.1` (HSRP) |
| 12 | RD | A | 45 | `10.1.12.0/26` | `.1` (HSRP) |
| 13 | DMZ | A (SW-DMZ only) | — | `172.16.0.0/28` | `.1` (HSRP on the edge routers) |
| 20 | CONDUCERE | B | 8 | `10.2.20.0/28` | `.1` |
| 21 | HR | B | 8 | `10.2.21.0/28` | `.1` |
| 22 | FINANCIAR | B | 20 | `10.2.22.0/27` | `.1` |
| 23 | VANZARI | B | 28 | `10.2.23.0/27` | `.1` |
| 24 | IOT | B | 10 | `10.2.24.0/28` | `.1` |
| 30 | CALITATE | C | 25 | `10.3.30.0/27` | `.1` |
| 31 | GUEST | C | 100 | `10.3.31.0/25` | `.1` |
| 40 | PRODUCTIE | D | 50 | `10.4.40.0/26` | `.1` |
| 41 | LOGISTICA | D | 20 | `10.4.41.0/27` | `.1` |
| 42 | OT | D | 25 | `10.4.42.0/27` | `.1` |
| 99 | MANAGEMENT | A, C (B and D reserved) | — | `10.99.<building>.0/27` | `.1` |
| 999 | NATIVE | trunks | — | unused native VLAN | — |
| 666 | BLACKHOLE | unused ports | — | — | — |

In Building A the gateway is redundant (HSRP: `.1` virtual, `.2` SW-CORE1, `.3` SW-CORE2). Static devices use `.2–.5` (`.4–.5` in A); DHCP starts at `.6`. SW-MAIN-B and the routers are managed through their loopback addresses. The internal servers use `10.1.10.4` (DNS), `.5` (log), `.6` (management) and `.7` (file).

## Port mapping

Cisco ports are `GiX/Y`; GNS3 simple switch ports are `eX`. Links between zones appear in both tables. Links added in stage 2 are marked *(new)*.

### Internet providers

| Device | Port | Connected to | Remote port |
|---|---|---|---|
| ISP1-Digi | Gi0/0 | ISP2-Vodafone | Gi0/0 *(new)* |
| ISP1-Digi | Gi0/1 | R-EDGE1 | Gi0/0 *(new)* |
| ISP1-Digi | Gi0/2 | R-HALA-D | Gi0/2 *(new)* |
| ISP1-Digi | Gi0/3 | R-ADMIN | Gi0/0 *(new)* |
| ISP1-Digi | Gi0/4 | INTERNET-USER | e0 *(new)* |
| ISP2-Vodafone | Gi0/1 | R-EDGE2 | Gi0/0 *(new)* |
| ISP2-Vodafone | Gi0/2 | R-HALA-D | Gi0/0 *(new)* |
| ISP2-Vodafone | Gi0/3 | R-ADMIN | Gi0/3 *(new)* |

### Building A

#### Edge and core

| Device | Port | Connected to | Remote port |
|---|---|---|---|
| R-EDGE1 | Gi0/0 | ISP1-Digi | Gi0/1 *(new)* |
| R-EDGE1 | Gi0/1 | SW-CORE1 | Gi1/3 *(new)* |
| R-EDGE1 | Gi0/2 | SW-CORE2 | Gi1/3 *(new)* |
| R-EDGE1 | Gi0/3 | SW-DMZ | e1 *(new)* |
| R-EDGE2 | Gi0/0 | ISP2-Vodafone | Gi0/1 *(new)* |
| R-EDGE2 | Gi0/1 | SW-CORE1 | Gi0/0 *(new)* |
| R-EDGE2 | Gi0/2 | SW-CORE2 | Gi0/0 *(new)* |
| R-EDGE2 | Gi0/3 | SW-DMZ | e2 *(new)* |
| SW-DMZ | e0 | WEB-DMZ | eth0 *(new)* |
| SW-CORE1 | Gi0/1 | SW-CORE2 | Gi0/1 |
| SW-CORE1 | Gi0/2 | SW-CORE2 | Gi0/2 |
| SW-CORE1 | Gi0/3 | SW-MAIN-B | Gi0/0 |
| SW-CORE1 | Gi1/0 | SW-MAIN-C | Gi0/0 |
| SW-CORE1 | Gi1/1 | SW-TEHNIC | Gi0/0 |
| SW-CORE1 | Gi1/2 | SW-SERVER | Gi0/0 |
| SW-CORE2 | Gi0/3 | SW-MAIN-B | Gi0/3 |
| SW-CORE2 | Gi1/0 | SW-MAIN-C | Gi0/3 |
| SW-CORE2 | Gi1/1 | SW-TEHNIC | Gi0/1 |
| SW-CORE2 | Gi1/2 | SW-SERVER | Gi0/1 |

#### Servers and IT/R&D

| Device | Port | Connected to | Remote port |
|---|---|---|---|
| SW-SERVER | Gi0/0 | SW-CORE1 | Gi1/2 |
| SW-SERVER | Gi0/1 | SW-CORE2 | Gi1/2 |
| SW-SERVER | Gi1/0 | SRV-DNS | eth0 |
| SW-SERVER | Gi1/1 | SRV-LOG | eth0 |
| SW-SERVER | Gi1/2 | SRV-MGMT | eth0 |
| SW-SERVER | Gi1/3 | SRV-FILE | eth0 |
| SW-TEHNIC | Gi0/0 | SW-CORE1 | Gi1/1 |
| SW-TEHNIC | Gi0/1 | SW-CORE2 | Gi1/1 |
| SW-TEHNIC | Gi1/0 | PC1-IT | e0 |
| SW-TEHNIC | Gi1/1 | ADMIN-IT | ens4 |
| SW-TEHNIC | Gi2/0 | PC1-RD | e0 |
| SW-TEHNIC | Gi2/1 | PC2-RD | e0 |
| SW-TEHNIC | Gi2/2 | BANC-TEST | e0 |

### Building B

| Device | Port | Connected to | Remote port |
|---|---|---|---|
| SW-MAIN-B | Gi0/0 | SW-CORE1 | Gi0/3 |
| SW-MAIN-B | Gi0/3 | SW-CORE2 | Gi0/3 |
| SW-MAIN-B | Gi1/0 | SW-COND | e0 |
| SW-MAIN-B | Gi1/1 | SW-BUC | e0 |
| SW-MAIN-B | Gi1/2 | SW-HR | e0 |
| SW-MAIN-B | Gi1/3 | SW-FIN | e0 |
| SW-MAIN-B | Gi2/0 | SW-VNZ | e0 |
| SW-COND | e1 | PC-Director | e0 |
| SW-COND | e2 | PC-asistent/secretar | e0 |
| SW-COND | e3 | Imprimanta | e0 |
| SW-HR | e1 | PC1-HR | e0 |
| SW-HR | e2 | PC2-HR | e0 |
| SW-FIN | e1 | PC1-FIN | e0 |
| SW-FIN | e2 | PC2-FIN | e0 |
| SW-VNZ | e1 | LAPTOP-VNZ | e0 |
| SW-VNZ | e2 | PC1-VNZ | e0 |
| SW-BUC | e1 | TV | e0 |
| SW-BUC | e2 | ESPRESSOR | e0 |

### Building C

| Device | Port | Connected to | Remote port |
|---|---|---|---|
| SW-MAIN-C | Gi0/0 | SW-CORE1 | Gi1/0 |
| SW-MAIN-C | Gi0/1 | SW-CALITATE | e0 |
| SW-MAIN-C | Gi0/2 | SW-GUEST | Gi0/0 |
| SW-MAIN-C | Gi0/3 | SW-CORE2 | Gi1/0 |
| SW-CALITATE | e1 | PC1-CAL | e0 |
| SW-CALITATE | e2 | PC2-CAL | e0 |
| SW-CALITATE | e3 | PC3-CAL | e0 |
| SW-CALITATE | e4 | PRINTER-CAL | e0 |
| SW-GUEST | Gi0/1 | Calculator-Prezentare | e0 |
| SW-GUEST | Gi0/2 | LAPTOP-G1 | e0 |
| SW-GUEST | Gi0/3 | LAPTOP-G2 | e0 |
| SW-GUEST | Gi1/0 | LAPTOP-G3 | e0 |

### Hall D (Deva)

| Device | Port | Connected to | Remote port |
|---|---|---|---|
| R-HALA-D | Gi0/0 | ISP2-Vodafone | Gi0/2 *(new)* |
| R-HALA-D | Gi0/1 | SW-MAIN-D | e0 |
| R-HALA-D | Gi0/2 | ISP1-Digi | Gi0/2 *(new)* |
| SW-MAIN-D | e1 | SW1-PROD | e0 |
| SW-MAIN-D | e2 | SW2-LOG | e0 |
| SW-MAIN-D | e3 | SW3-DIS | e0 |
| SW1-PROD | e1 | PC1-PROD | e0 |
| SW1-PROD | e2 | PC2-PROD | e0 |
| SW2-LOG | e1 | PC1-LOG | e0 |
| SW2-LOG | e2 | PRINTER-LOG | e0 |
| SW3-DIS | e1 | PLC1 | e0 |
| SW3-DIS | e2 | PLC2 | e0 |
| SW3-DIS | e3 | HMI-1 | e0 |

### Admin (NOC)

| Device | Port | Connected to | Remote port |
|---|---|---|---|
| R-ADMIN | Gi0/0 | ISP1-Digi | Gi0/3 *(new)* |
| R-ADMIN | Gi0/1 | NOC-PC1 | ens4 |
| R-ADMIN | Gi0/2 | NOC-PC2 | e0 |
| R-ADMIN | Gi0/3 | ISP2-Vodafone | Gi0/3 *(new)* |
| NOC-PC1 | ens5 | NAT1 | nat0 *(new)* |

## Scope (CCNA modules 1–3)

| Stage | Contents |
|---|---|
| **ITN** | IPv4 addressing plan with VLSM, basic configuration and hardening (SSH), static and default routes, DHCPv4 (server and relay) |
| **SRWE** | VLANs and 802.1Q trunks, inter-VLAN routing (SVIs and router-on-a-stick), Rapid PVST+, PortFast, BPDU guard, EtherChannel (LACP), HSRP, port security, DHCP snooping |
| **ENSA** | OSPF (multi-area, one area per building), standard/extended/named ACLs, NAT/PAT and static NAT, IP SLA with tracked default routes for ISP failover, NTP, syslog, SNMP, CDP/LLDP, site-to-site VPN (GRE/IPsec) |
| **Optional** | Dedicated DMZ firewall, BGP towards the ISPs, QoS (theoretical) |
| **Extension** | IPv6 dual-stack and an analysis of IPv6-specific security risks |

Wireless is out of scope, since GNS3 does not simulate it well.

## Python automation

An application that:

- **generates** device configurations from templates;
- **pushes** configurations to devices over SSH;
- **backs up** configurations periodically;
- **verifies** network state (interfaces, OSPF neighbors, connectivity) and security compliance.

It is developed on ADMIN-IT (inside the company) and then run from NOC-PC1 (the integrator's office) over the VPN.

## Tech stack

- **GNS3** for simulation
- **Cisco IOSvL2** (managed L2/L3 switches) and **IOSv** (routers); IOL as a lighter option for the final build
- **GNS3 Ethernet switch** for simple access switches
- **VPCS** for end hosts, **Debian 12** for servers and admin stations (Docker and QEMU)
- **Python** for automation

## Status

- [x] Project proposal approved
- [x] Stage 1: topology designed and cabled in GNS3 (Buildings A, B, C, Hall D, NOC, DMZ)
- [x] Second Internet provider added (dual-homing for HQ, Hall D and NOC)
- [x] Stage 2: address ranges, VLANs and VLSM plan
- [x] Second edge router (R-EDGE2) and SW-DMZ added
- [x] Stage 3: Building C configured (hardening, VLANs, trunk)
- [x] Stage 4: Building B configured (hardening, VLANs)
- [x] Stage 5: Building A configured (core switches, EtherChannel, Rapid PVST+, server and IT/R&D access)
- [x] Stage 6: Hall D configured (router-on-a-stick, VLANs)
- [x] Stage 7: campus routing (SVIs, HSRP, routed links, multi-area OSPF) with failover tests
- [x] Stage 8: Internet edge (default route with IP SLA tracking, NAT/PAT, DMZ) with ISP failover test
- [x] Stage 9: Hall D and NOC connected (dual ISP, GRE over IPsec, OSPF over VPN) with failover tests
- [ ] DHCP
- [ ] Security: ACLs (OT, IoT, Guest, DMZ), port security, DHCP snooping
- [ ] Python application
- [ ] Optional extensions and IPv6
- [ ] Thesis write-up
