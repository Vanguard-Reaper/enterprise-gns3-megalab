# Enterprise Network Mega-Lab (GNS3)

A 4-phase enterprise network built, secured, and stress-tested from scratch in GNS3—progressing from a redundant 3-tier Cisco campus to dual-ISP BGP, IPsec tunnels, firewalling, and network automation.

## Roadmap

- [x] **Phase 1:** 3-Tier Campus Core, High Availability (HSRP/LACP/Rapid-PVST+), Multi-Area OSPF & Core Services
- [ ] **Phase 2:** Dual-ISP WAN Simulation, eBGP Multi-Homing, IPsec IKEv2 VTI Tunnels & Python Netmiko Automation
- [ ] **Phase 3:** Perimeter Security, Segmentation & Monitoring
- [ ] **Phase 4:** Cloud Connectivity & Infrastructure Automation

---

## Phase 1 — Campus Core, Redundancy & Core Services

![Phase 1 Campus Topology](phase-1/diagrams/phase1-topology.png)

### Key Technologies Implemented
- **Layer 2 & First-Hop Redundancy:** VLANs 10 (`Employees`), 20 (`IT Admin`), 30 (`Guests`), 40 (`Servers`), and 99 (`Management`), native VLAN `999`, blackhole VLAN `666`, **LACP EtherChannel (`Po1`)**, **Rapid-PVST+** aligned with **HSRP v2** + uplink tracking, PortFast, BPDU Guard, and DHCP Snooping.
- **Core Routing:** **Multi-Area OSPF** (Areas 0, 1, 2), ABR route summarization (`10.10.0.0/17` & `10.20.0.0/16`), point-to-point links, **MD5 authentication**, and deterministic primary/backup path tuning (`R-CORE1` cost 10 vs. `R-CORE2` cost 20).
- **Core Services:** Offline **Windows Server 2022 (`10.20.40.10`)** running relayed DHCP, internal DNS (`megalab.local`), and Stratum 1 NTP synchronization.

### Validation & Configurations
- **Validation Report (15/15 Passed):** [`phase-1/validation-report.md`](phase-1/validation-report.md)
- **Annotated Raw Test Logs:** [`phase-1/tests/`](phase-1/tests/)
- **Device Configurations:** [`R-CORE1.cfg`](phase-1/configs/R-CORE1.cfg) · [`R-CORE2.cfg`](phase-1/configs/R-CORE2.cfg) · [`R-SRV.cfg`](phase-1/configs/R-SRV.cfg) · [`SW-SRV.cfg`](phase-1/configs/SW-SRV.cfg) · [`DS1.cfg`](phase-1/configs/DS1.cfg) · [`DS2.cfg`](phase-1/configs/DS2.cfg) · [`ACC1.cfg`](phase-1/configs/ACC1.cfg) · [`ACC2.cfg`](phase-1/configs/ACC2.cfg)
