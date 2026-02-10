# TriNet-VLAN Enterprise Network Topology

![Network Topology](Project.png)

---

## 1. Project Description

TriNet-VLAN Enterprise Network is a large-scale enterprise network design
implemented using Cisco Packet Tracer.  
The project demonstrates advanced IP addressing, VLAN segmentation,
inter-VLAN routing, multilayer switching, and static routing across
three major autonomous network domains.

This project simulates a real-world enterprise environment where
multiple geographically or logically separated networks communicate
through WAN point-to-point links.

---

## 2. Network Architecture Overview

The network is divided into **three major networks**:

### 🔹 Network 1 – Branch Network
- Address Range: **192.168.1.0/24**
- VLANs: **10, 20, 30**
- Devices: Access switches, router-on-a-stick
- Purpose: Small office / branch operations

### 🔹 Network 2 – Campus Network
- Address Range: **180.19.0.0/16**
- VLANs: **40, 50, 60, 70, 80**
- Devices: Multilayer switch, access switches
- Purpose: Enterprise campus with high host density

### 🔹 Network 3 – Core / Data Center Network
- Address Range: **90.0.0.0/8**
- VLANs: **90, 100, 110, 120, 130**
- Devices: Multiple access switches and router-on-a-stick
- Purpose: Large-scale data center and services network

---

## 3. VLAN Design Summary

| Network | VLAN | Hosts | Subnet |
|------|------|------|------|
| Net 1 | 10 | 62 | 192.168.1.0/26 |
| Net 1 | 20 | 30 | 192.168.1.64/27 |
| Net 1 | 30 | 5 | 192.168.1.96/29 |
| Net 2 | 40 | 30,000 | 180.19.0.0/17 |
| Net 2 | 50 | 15,000 | 180.19.128.0/18 |
| Net 2 | 60 | 5,000 | 180.19.192.0/19 |
| Net 2 | 70 | 1,000 | 180.19.224.0/22 |
| Net 2 | 80 | 500 | 180.19.228.0/23 |
| Net 3 | 90 | 5,000,000 | 90.0.0.0/9 |
| Net 3 | 100 | 1,000,000 | 90.128.0.0/12 |
| Net 3 | 110 | 400,000 | 90.144.0.0/13 |
| Net 3 | 120 | 100,000 | 90.152.0.0/15 |
| Net 3 | 130 | 40,000 | 90.154.0.0/16 |

---

## 4. Routing Design

- Static routing is implemented across all routers
- Router-on-a-Stick is used in Networks 1 and 3
- Multilayer switching with SVIs is used in Network 2
- WAN point-to-point links interconnect all routers

---

## 5. Tools & Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- VLANs and Trunking (802.1Q)
- Static Routing
- Multilayer Switching

---

## 6. Author

**EDWIN MWANGI**  
Networking & ICT  
Enterprise Network Design Project
