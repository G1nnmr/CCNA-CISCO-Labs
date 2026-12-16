# CCNA-network-labs
![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-Labs-1BA0D7?style=flat&logo=cisco&logoColor=white)

A hands-on lab in Cisco packet tracer documenting my daily progress, practicing diverse network topology scenarios and building practical muscle memory in topology design, CLI configuration, connectivity verification, and systematic troubleshooting.

---

## 🎯 Lab Workflow

Every lab in this repository is sourced from varied training materials, enterprise scenarios, and self-built topologies to expose me to different network designs and failure modes. For each lab, I follow a strict engineering workflow:

1. **Analyze the Topology:** Identify subnets, VLANs, and traffic paths before configuring devices.
2. **Configure & Secure:** Build clean switching, routing, IP services, and basic security controls.
3. **Verify Connectivity:** Prove reachability using `show` commands, `ping`, and `traceroute`—not just green link lights.
4. **Break & Troubleshoot:** Troubleshoot misconfigurations to build fast, methodical fault-isolation habits.

---

## 📂 Topics & Labs

| # | Topic | Focus Areas | Status | Folder |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Switching & VLANs** | Access/Trunk ports, 802.1Q, Inter-VLAN Routing, STP | Active | [Open Folder](./01-switching-and-vlans/README.md) |
| **02** | **Routing & OSPF** | VLSM Subnetting, Static Routes, Single-Area OSPF | Active | [Open Folder](./02-routing-and-ospf/README.md) |
| **03** | **ACLs & NAT** | Standard/Extended ACLs, Static NAT, PAT | Planned | [Open Folder](./03-acls-and-nat/README.md) |
| **04** | **DHCP, DNS & Services** | DHCP Relay, DNS, NTP, Syslog, CDP/LLDP | Planned | [Open Folder](./04-dhcp-dns-services/README.md) |
| **05** | **Security & Troubleshooting** | Port Security, Fault Isolation Scenarios | Planned | [Open Folder](./05-security-and-troubleshooting/README.md) |

---

## Repository Layout

```text
ccna-network-labs/
├── README.md
├── .gitignore
├── 01-switching-and-vlans/
├── 02-routing-and-ospf/
├── 03-acls-and-nat/
├── 04-dhcp-dns-services/
└── 05-security-and-troubleshooting/
