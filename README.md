# CCNA_STUDY_NOTES
My personal notes for the Cisco CCNA 200-301 exam.
## Table of Contents
1. [Introduction to Networking 
2. [OSI Model](#osi-model)  
3. [TCP/IP Model](#tcpip-model)  
4. [Networking Devices](#networking-devices)  
5. [IP Addressing](#ip-addressing)  
6. [Subnetting](#subnetting)  
7. [Routing](#routing)  
8. [VLANs (Virtual LANs)](#vlans-virtual-lans)  
9. [ACL (Access Control List)](#acl-access-control-list)  
10. [WAN Technologies](#wan-technologies)  
11. [Network Security Basics](#network-security-basics)  
12. [Cisco IOS Commands](#cisco-ios-commands)

---

## 1. Introduction to Networking
Networking is the process of connecting multiple devices (computers, routers, switches) to share resources and information.  

**Diagram Placeholder:**  
![Network Diagram](link-to-diagram.png)

---

## 2. OSI Model
The OSI Model has 7 layers which define how data travels through a network.  

**Layers (Top to Bottom):**  
1. Application  
2. Presentation  
3. Session  
4. Transport  
5. Network  
6. Data Link  
7. Physical  

**Mnemonic:** All People Seem To Need Data Processing  

**Diagram Placeholder:**  
![OSI Model](link-to-osi-diagram.png)

---

## 3. TCP/IP Model
The TCP/IP model is simpler and widely used in real-world networking.  

- Application Layer  
- Transport Layer  
- Internet Layer  
- Network Access Layer  

**Diagram Placeholder:**  
![TCP/IP Model](link-to-tcpip-diagram.png)

---

## 4. Networking Devices
| Device        | Function                                                      |
|---------------|---------------------------------------------------------------|
| Router        | Connects different networks                                   |
| Switch        | Connects devices in the same network (LAN)                   |
| Hub           | Sends data to all connected devices                           |
| Access Point  | Provides wireless connectivity                                 |

---

## 5. IP Addressing
- **IPv4:** 32-bit address (Example: 192.168.1.1)  
- **IPv6:** 128-bit address (Example: 2001:db8::1)  

**IPv4 Classes:**  
| Class | Range        | Default Subnet Mask |
|-------|-------------|------------------|
| A     | 1–126       | 255.0.0.0        |
| B     | 128–191     | 255.255.0.0      |
| C     | 192–223     | 255.255.255.0    |

**Private IP Ranges:**  
- Class A: 10.0.0.0 – 10.255.255.255  
- Class B: 172.16.0.0 – 172.31.255.255  
- Class C: 192.168.0.0 – 192.168.255.255  

---

## 6. Subnetting
Subnetting divides a large network into smaller, manageable networks.  

**Example:**  
- IP: 192.168.1.0/24  
- Subnet Mask: 255.255.255.0  
- Total Hosts: 254  

**Diagram Placeholder:**  
![Subnetting Diagram](link-to-subnetting.png)

---

## 7. Routing
Routing determines how data travels between networks.  

- **Static Routing:** Manually configured routes  
- **Dynamic Routing:** Uses protocols like RIP, OSPF, EIGRP, BGP  

**Diagram Placeholder:**  
![Routing Diagram](link-to-routing.png)

---

## 8. VLANs (Virtual LANs)
VLAN divides a switch into multiple logical networks for security and efficiency.  

**Diagram Placeholder:**  
![VLAN Diagram](link-to-vlan.png)

---

## 9. ACL (Access Control List)
ACL is used to allow or deny traffic on routers or firewalls.  

**Example Command:**  
```bash
access-list 1 permit 192.168.1.0 0.0.N
