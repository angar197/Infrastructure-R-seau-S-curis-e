# Secure School Network Infrastructure

## 📌 Overview
This project presents the design and implementation of a secure network for a primary and secondary school. 
The network ensures segmentation, secure access, and controlled communication between different user groups 
(students, teachers, administration, guests).

## 🏗️ Architecture
- Multi-layer network design (Core + Access)
- VLAN segmentation for different user roles
- Firewall with INSIDE / DMZ / OUTSIDE zones
- Dedicated servers (DHCP, DNS, Web)

![Topology](topology.png)

## ⚙️ Technologies Used
- Cisco Packet Tracer
- VLANs, OSPF, ACLs
- NAT (PAT)
- DHCP, DNS
- Cisco ASA Firewall

## 🔐 Security Features
- Network segmentation using VLANs
- ACL rules to control traffic between zones
- Firewall with DMZ for public services
- SSH access secured with RSA keys
- NAT (PAT) for secure internet access

## 🌐 Network Configuration
- VLANs:
  - VLAN 10: Administration
  - VLAN 20: Teachers
  - VLAN 30: Students
  - VLAN 40: Guests

- Dynamic routing using OSPF
- DHCP configured for automatic IP allocation

## 🧪 Tests & Results
- Successful communication between VLANs (controlled)
- Access to web server via DMZ
- Internet access via NAT
- Traffic filtering enforced using ACLs

## 📸 Screenshots
(Add your screenshots here)

## 📁 Files
- `school-network.pkt` → Packet Tracer project
- `rapport.pdf` → Full documentation