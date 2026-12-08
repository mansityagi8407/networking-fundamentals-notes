# 02. OSI Model

---

## What is the OSI Model?

**OSI** stands for **Open Systems Interconnection**.

- A **reference model** that explains how data travels from one device to another over a network.
- Splits the whole process into **7 layers**.
- Each layer has its own job and talks only to the layer directly above and below it.
- Helps in **understanding, designing and troubleshooting** networks.

---

## The 7 Layers

| Layer | Name | Main Job | Data Unit (PDU) | Examples |
|:-----:|------|----------|-----------------|----------|
| 7 | **Application** | Interface between the user/app and the network | Data | HTTP, HTTPS, DNS, FTP, SMTP, SSH |
| 6 | **Presentation** | Translation, encryption and compression of data | Data | TLS/SSL, JPEG, ASCII |
| 5 | **Session** | Starts, manages and ends sessions between devices | Data | Session setup and teardown |
| 4 | **Transport** | End-to-end delivery, ports, segmentation, reliability | Segment (TCP) / Datagram (UDP) | TCP, UDP |
| 3 | **Network** | Logical addressing and routing between networks | Packet | IP, routers |
| 2 | **Data Link** | Delivery within the same network using MAC addresses | Frame | Ethernet, switches, bridges |
| 1 | **Physical** | Transmission of raw bits over the medium | Bits | Cables, signals, hubs, repeaters |

---

## Layer-by-Layer Notes

### Layer 7: Application
- The layer closest to the user.
- Provides network services to applications like browsers and email clients.
- Examples: HTTP/HTTPS (web), DNS (name to IP), SMTP (email), FTP (file transfer), SSH (remote login).

### Layer 6: Presentation
- Makes sure data is in a form the receiving side can understand.
- Handles **translation**, **encryption** and **compression**.

### Layer 5: Session
- Opens, maintains and closes the **conversation** between two devices.

### Layer 4: Transport
- Responsible for **end-to-end communication**.
- Uses **port numbers** to identify the application.
- **TCP:** reliable, connection-oriented, ordered delivery.
- **UDP:** fast, connectionless, no delivery guarantee.

### Layer 3: Network
- Adds **IP addresses** (source and destination).
- **Routing:** finds the path between different networks.
- Devices: **routers**.

### Layer 2: Data Link
- Delivers data between devices on the **same network**.
- Uses **MAC addresses**.
- Devices: **switches** and **bridges**.

### Layer 1: Physical
- Sends actual **bits** (1s and 0s) as electrical, light or radio signals.
- Covers cables, connectors and signals.
- Devices: **hubs** and **repeaters**.

---

## Where Network Devices Fit

| Device | OSI Layer |
|--------|-----------|
| Repeater, Hub | Layer 1 (Physical) |
| Bridge, Switch | Layer 2 (Data Link) |
| Router, Layer 3 Switch | Layer 3 (Network) |

---

## Encapsulation and Decapsulation

**Encapsulation (sender side):** data moves **down** from Layer 7 to Layer 1, and each layer adds its own **header**.

```
Layer 7-5   Data
Layer 4     Segment   = TCP/UDP header + Data
Layer 3     Packet    = IP header + Segment
Layer 2     Frame     = Frame header + Packet (+ trailer)
Layer 1     Bits      = 1s and 0s on the wire
```

**Decapsulation (receiver side):** data moves **up** from Layer 1 to Layer 7, and each layer removes its header.

---

## Memory Tricks

**Layer 7 to 1:** *All People Seem To Need Data Processing*

**Layer 1 to 7:** *Please Do Not Throw Sausage Pizza Away*

(Application, Presentation, Session, Transport, Network, Data Link, Physical)

---

## Quick Summary

- OSI has **7 layers**: Application, Presentation, Session, Transport, Network, Data Link, Physical.
- Data is **encapsulated** going down and **decapsulated** coming up.
- **Layer 1:** bits, **Layer 2:** frames and MAC, **Layer 3:** packets and IP, **Layer 4:** segments, ports and TCP/UDP.
- Hubs work at Layer 1, switches at Layer 2, routers at Layer 3.
