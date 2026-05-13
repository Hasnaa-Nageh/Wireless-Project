# Wireless Network Design Project

##  Project Overview
This project demonstrates the design and implementation of a complete wireless network infrastructure using Cisco Packet Tracer.

The network simulates a real-world company environment consisting of:
- A four-floor main office building
- A separate remote department

The project ensures:
- Full connectivity between all departments
- Secure wireless communication
- Proper IP addressing and routing configuration

---

#  Company Structure

## Main Office Building
The main office building contains four floors, where each floor represents a different department.

Each floor includes:
- Wireless Router / Access Point
- Wireless Devices
- Secure Wireless Connectivity

## Remote Department
A separate department located outside the main building and connected through a central router.

---

#  Network Topology

The network consists of:
- 1 Central Router
- 4 Wireless Routers / Access Points
- 1 Remote Department Router
- Multiple Wireless Clients

All networks are interconnected to allow seamless communication.

---

#  IP Addressing Scheme

## Main Building Network
```bash
192.168.20.0/24
```

---

## Separate Department Network
```bash
192.168.10.0/24
```

| Device Type | IP Range |
|------|------|
| Department Devices | 192.168.10.1 - 192.168.10.100 |

---

#  Wireless Configuration

Each floor has a unique SSID.

| Floor | SSID |
|------|------|
| Floor 1 | Company_Floor1 |
| Floor 2 | Company_Floor2 |
| Floor 3 | Company_Floor3 |
| Floor 4 | Company_Floor4 |
| Remote Department | Company_Remote |

---

#  Wireless Security

All wireless networks are secured using:
- WPA2-PSK
- Strong Password Authentication

---

#  Configuration Steps

## 1. Configure Router Interfaces
Assign IP addresses and enable interfaces.

```bash
no shutdown
```

## 2. Configure Wireless Routers
For each router:
- Set SSID
- Configure WPA2 security
- Assign IP address
- Enable DHCP if needed

## 3. Configure Wireless Clients
- Connect devices to the correct SSID
- Enter wireless password
- Verify IP assignment

## 4. Test Connectivity
Use:
- `ping`
- Packet Tracer Simulation Mode

Verify:
- Inter-floor communication
- Remote department connectivity
- Router reachability

---

#  Security Features

Implemented security measures:
- WPA2 Encryption
- Unique SSIDs
- Password-Protected Access

#  Software Used

- Cisco Packet Tracer

---
