# Enterprise Network Security Project

A Cisco Packet Tracer enterprise network project demonstrating routing, firewall configuration, access control, authentication, and network services.

---

## Project Overview

The topology contains multiple network segments connected through Cisco routers, switches, and an ASA firewall.

The project includes:

* Cisco Routers
* Cisco ASA Firewall
* Cisco Switches
* Static Routing
* Access Control Lists (ACLs)
* AAA Authentication
* TACACS+
* RADIUS
* Network Security Controls
* HTTP/HTTPS
* FTP
* Mail Server
* AAA Server
* PVST

---

## Network Topology

The project contains three main networks:

### Net-01

```text
192.161.52.64/26
```

Gateway:

```text
192.161.52.65
```

This network contains the administrative network and several servers.

---

### Net-02

```text
192.161.52.0/26
```

Gateway:

```text
192.161.52.1
```

Connected through `R-SALEEM`.

---

### Net-03

```text
192.168.52.0/24
```

Gateway:

```text
192.168.52.1
```

Connected to the ASA firewall.

---

## Routers

### R-SALEEM

Main router connecting Net-02, Net-01, and the ASA firewall.

| Interface          | IP Address      | Connection   |
| ------------------ | --------------- | ------------ |
| GigabitEthernet0/0 | 192.161.52.1/26 | Net-02       |
| GigabitEthernet0/1 | 10.10.10.9/30   | R-AL_RAHIMI  |
| GigabitEthernet0/2 | 20.20.20.9/30   | ASA Firewall |

Configured features include:

* AAA
* Local authentication
* TACACS+
* RADIUS
* Static routing
* Extended ACLs
* Login protection
* Password security

---

### R-AL_RAHIMI

Router connected to Net-01 and R-SALEEM.

| Interface          | IP Address       | Connection    |
| ------------------ | ---------------- | ------------- |
| GigabitEthernet0/0 | Not configured   | Net-01 Switch |
| GigabitEthernet0/1 | 10.10.10.10/30   | R-SALEEM      |
| GigabitEthernet0/2 | 192.161.52.65/26 | Net-01        |

Static routing is configured toward the `192.161.52.0/26` network.

---

## ASA Firewall

The Cisco ASA connects Net-03 with R-SALEEM.

### Interfaces

| Interface          | IP Address      | Connection |
| ------------------ | --------------- | ---------- |
| GigabitEthernet1/1 | 192.168.52.1/24 | Net-03     |
| GigabitEthernet1/2 | 20.20.20.10/30  | R-SALEEM   |

The remaining ASA interfaces are shutdown.

### Inspection

The ASA configuration includes inspection for:

* DNS
* FTP
* TFTP

The global inspection policy is applied using:

```text
service-policy global_policy global
```

---

## Authentication and AAA

The project contains an AAA server:

```text
192.161.52.123/26
```

Default gateway:

```text
192.161.52.65
```

`R-SALEEM` is configured with the following authentication methods:

* Local authentication
* TACACS+
* RADIUS

### TACACS+

Server:

```text
192.161.52.123
```

### RADIUS

Server:

```text
192.161.52.123
```

Authentication port:

```text
1645
```

---

## Access Control Lists

Several ACLs are configured on `R-SALEEM`.

### ACL 52

Blocks traffic from:

```text
192.161.52.18
```

and permits other traffic.

### ACL 121

Contains restrictions related to:

* UDP traffic
* FTP
* SMTP

### SALEEM-ACL

Contains restrictions related to:

* ICMP
* HTTP
* HTTPS

Other IP traffic is permitted.

---

## Network Security

Login protection is configured on `R-SALEEM`:

```text
login block-for 100 attempts 4 within 25
```

Password security is also configured:

```text
service password-encryption
security passwords min-length 8
```

---

## Switching

The topology contains three Cisco switches:

* Switch0
* Switch1
* Switch2

The switches use PVST:

```text
spanning-tree mode pvst
```

The current switch configurations are primarily based on the default interface configuration.

---

## Servers

The topology contains several server devices.

### AAA-SERVER

Used for AAA-related services.

```text
IP Address: 192.161.52.123
Subnet Mask: 255.255.255.192
Default Gateway: 192.161.52.65
```

### MAIL-SERVER

Provides mail server functionality.

### HTTP-SERVER

Provides HTTP/HTTPS services.

### FTP-SERVER

Provides FTP services.

---

## Addressing Summary

| Network         | Address          |
| --------------- | ---------------- |
| Net-01          | 192.161.52.64/26 |
| Net-02          | 192.161.52.0/26  |
| Net-03          | 192.168.52.0/24  |
| Router Link     | 10.10.10.8/30    |
| ASA-Router Link | 20.20.20.8/30    |

---

## Main Devices

```text
R-SALEEM
R-AL_RAHIMI
Cisco ASA

Switch0
Switch1
Switch2

AAA-SERVER
MAIL-SERVER
HTTP-SERVER
FTP-SERVER
```

---

## Files

```text
Project/
│
├── Project.pkt
├── CONFIGURATIONS.txt
└── README.md
```

### Project.pkt

The Cisco Packet Tracer project containing the complete network topology and configuration.

### CONFIGURATIONS.txt

Contains the collected configurations and addressing information for the network devices.

### README.md

Contains an overview of the project, topology, addressing, devices, security configurations, authentication, routing, firewall, and server services.

---

## Platform

Cisco Packet Tracer

---

## Project Status

The documentation reflects the configurations currently present in the Cisco Packet Tracer project.



## Author

**Saleem Al-Rhimi**

Cybersecurity Student

