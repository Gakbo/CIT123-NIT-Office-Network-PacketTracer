# NIT Small Office Network (Cisco Packet Tracer)

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Network](https://img.shields.io/badge/Network-192.168.1.0%2F24-2E7D32)
![Wi-Fi](https://img.shields.io/badge/Wi--Fi-WPA2--PSK-6A1B9A)
![draw.io](https://img.shields.io/badge/Design-draw.io-F08705?logo=diagramsdotnet&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The network of a small company called **NIT** ("Networking and IT services"), built in **Cisco Packet Tracer** and documented in **draw.io**. Ten employees with PCs share a printer. A single server gives every device its address (**DHCP**), resolves names (**DNS**) and hosts the company website at `www.nit.net` (**HTTP**). In the second task, a **wireless access point** lets three employees connect their laptops over WPA2 Wi-Fi.

> 🎓 Assignment #2 for **CIT-123: Introduction to Networking**

---

## 📸 Topology

| Task 1: wired office | Task 2: with Wi-Fi |
|:---:|:---:|
| <img src="docs/images/01-task1-topology.png" width="440"> | <img src="docs/images/02-task2-topology.png" width="440"> |

**Design figure (draw.io)**

<img src="docs/images/03-drawio-design.png" width="620">

---

## 📋 Assignment Requirements

**Task 1** (start from the instructor's `NIT.pkt`, which has the router and the ISP cloud)
- About 10 employees, each with a PC, sharing one network printer, all on one Ethernet LAN
- One server provides **DHCP**, **DNS** and a simple **web page** at `www.NIT.net`
- Network `192.168.1.0/24`; the default gateway is the company router, which connects to an ISP
- All devices connected and able to communicate

**Task 2** (saved as `NITWithWiFi.pkt`)
- Add a **wireless access point** (not a wireless router) for three employees' laptops
- Wi-Fi name `NIT-Wi-Fi`, **WPA2** security, password `NIT@ATdwZ0` (given in the assignment)

---

## 🖧 Devices and Addresses

| Device | Address | How |
|---|---|---|
| Server DHCP (DHCP, DNS, HTTP) | 192.168.1.1 | Static |
| PC-employee1 … PC-employee10 | 192.168.1.2 – 192.168.1.11 | DHCP |
| Printer1 | 192.168.1.12 | DHCP |
| Laptop1, Laptop2, Laptop3 (Task 2) | from the DHCP pool | DHCP over Wi-Fi |
| Switch1 (2960-24TT) | – | Every device connects to it |
| Access Point1 (Task 2) | – | `NIT-Wi-Fi`, WPA2-PSK |
| Router1 | Fa0/0 192.168.2.1, Fa1/0 192.168.1.1 (shut down), Se2/0 23.25.41.100 | From the starter file |
| Cloud2 | – | The ISP |

**Server settings**

| Service | Setting |
|---|---|
| DHCP | Pool `serverPool`: gateway 192.168.1.1, DNS 192.168.1.1, mask 255.255.255.0 |
| DNS | A record `www.nit.net` → 192.168.1.1 |
| HTTP | `index.html` with the heading "Welcome To HW2" |

---

## ✅ Testing

These screenshots are from the report:

| Test | Result |
|---|---|
| PC gets its settings from DHCP | <img src="docs/images/07-pc-dhcp.png" width="420"> |
| Open `http://www.nit.net` in a PC's browser | <img src="docs/images/08-browser.png" width="420"> |
| Ping PCs from the server | <img src="docs/images/09-ping.png" width="300"> |
| Send packets from three PCs to the printer | <img src="docs/images/10-printer-pdu.png" width="420"> |
| Laptops find `NIT-Wi-Fi` (WPA2-PSK) and connect with the password | <img src="docs/images/11-wifi-connect.png" width="420"> |

<details>
<summary>Server configuration screenshots</summary>

| DHCP | DNS | HTTP |
|:---:|:---:|:---:|
| <img src="docs/images/04-dhcp.png" width="300"> | <img src="docs/images/05-dns.png" width="300"> | <img src="docs/images/06-http.png" width="300"> |

</details>

---

## ⚠️ Known Issues

The files are published exactly as they were submitted. Everything **inside the office works** (DHCP, DNS, the website, pings, the printer and Wi-Fi), but these problems were found when the files were checked:

| # | Problem | Effect | Fix |
|---|---|---|---|
| 1 | The switch is cabled to the router's **Fa0/0**, which is on **192.168.2.0/24**, not the office network | The router isn't reachable from the office, so there is **no Internet access** | Cable the switch to **Fa1/0** (192.168.1.1, already set up in the starter file) and enable it with `no shutdown` |
| 2 | The server uses **192.168.1.1**, the router's office address, and the DHCP pool gives 192.168.1.1 as the **default gateway** | Every device uses the server as its gateway | Give the server another static address. The starter file's NAT rule (`ip nat inside source static 192.168.1.13 23.25.41.100`) suggests **192.168.1.13**. Update the DNS server address and the `www.nit.net` record to match |
| 3 | The DHCP pool starts at **192.168.1.0**, the network's own address | Works in Packet Tracer, but isn't a valid host address | Start the pool at 192.168.1.2 or higher, and leave out the static addresses |
| 4 | The laptops are labeled **192.168.0.100–104**, but they get 192.168.1.x addresses from the server | Labels only | Update the labels |
| 5 | The draw.io figure shows a "Home Router" (a wireless router) for the laptops, on 192.168.0.x | The final Packet Tracer file uses an access point, as the assignment asks | Redraw that part as an access point on 192.168.1.0/24 |
| 6 | `NITWithWiFi.pkt` has an extra, empty DHCP pool, and AAA test accounts on the server | Not used | Delete them |

---

## 🚀 Open the Project

1. Install **Cisco Packet Tracer 8.2.1 or newer** (free with a [Cisco Networking Academy](https://www.netacad.com/) account).
2. Clone the repository:
   ```bash
   git clone https://github.com/Gakbo/CIT123-NIT-Office-Network-PacketTracer.git
   ```
3. Open `NIT.pkt` (Task 1) or `NITWithWiFi.pkt` (Task 2).
4. Open `design/NIT-design.drawio` with [draw.io](https://app.diagrams.net/) (desktop or web).

---

## 📂 Project Structure

```
.
├── NIT.pkt                                # Task 1: wired office network (16 devices)
├── NITWithWiFi.pkt                        # Task 2: plus access point and 3 laptops (20 devices)
├── design/
│   └── NIT-design.drawio                  # Network design figure
└── docs/
    ├── CIT-123 Assignment 2 Report.docx   # Report with screenshots (name and ID removed)
    └── images/                            # Topology, configuration and test screenshots
```

The student's name and ID were removed from the report and from its document properties. Nothing else was changed.

---

## 📚 Course Information

| | |
|---|---|
| **Course** | CIT-123: Introduction to Networking |
| **Assignment** | #2: Small office network design |
| **Tools** | Cisco Packet Tracer 8.2.1, draw.io |
| **Author** | [Gakbo](https://github.com/Gakbo) |

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
