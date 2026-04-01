# 🌐 Campus Network with LACP, Trunking, and DHCP on Layer 3 Switch

## 📌 Project Overview

This project simulates a small enterprise campus network where a **Layer 3 multilayer switch** functions as both the **core routing device** and the **central DHCP server**. The network consists of four VLANs, each serving a different group of end devices. Layer 2 access switches connect back to the core using **EtherChannel (LACP)** with **trunk links** to carry all VLAN traffic.

The design emphasizes:
- Centralized IP address management via DHCP
- Scalability through VLAN segmentation
- Redundancy and bandwidth aggregation using LACP
- Efficient inter-VLAN routing on the core switch

---

## 🧱 Network Topology
![Diagram](lacp-dns-project-diagram.png)
![Diagram 2](cisco-diagram.png)


---

## 🧩 VLAN & Subnet Allocation

| VLAN ID | Name         | Subnet          | DHCP Pool | Devices                |
|---------|--------------|-----------------|-----------|------------------------|
| 10      | Engineering  | 192.168.10.0/24 | Yes       | PC1, PC2              |
| 20      | HR           | 192.168.20.0/24 | Yes       | PC3                    |
| 30      | Sales        | 192.168.30.0/24 | Yes       | PC4, PC5                    |
| 40      | Management   | 192.168.40.0/24 | Yes       | PC6               |

---

## ⚙️ Key Technologies Used

- **Multilayer Switching (MLS)** – Layer 3 routing between VLANs.
- **DHCP Server** – Configured on the core Layer 3 switch to assign IPs dynamically.
- **VLAN Trunking (802.1Q)** – Trunk links carry all VLANs between switches.
- **LACP (Link Aggregation Control Protocol)** – Bundles multiple physical links into a single logical **port-channel** for redundancy and increased bandwidth.
- **EtherChannel** – Used on all connections between the core and access switches.

---






Disclaimer: The exec-timeout 0 0  removes the timeout function and is to prevent unnecessary lockouts, do not use in enterprise environments.

- [Stage 1](stage-1.md)
- [Stage 2](stage-2.md)
- [Stage 3](stage-3.md)
- [Stage 4](stage-4.md)
- [Save Config](save-configurations.md)



