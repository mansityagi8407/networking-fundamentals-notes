# 01. Network Fundamentals: Network Devices

**Date:** 6 Dec 2026

**Topic:** How data flows through the internet

---

## Hosts

Hosts are any device which sends or receives traffic.

**Examples:** computer, laptop, phones, servers, etc.

Also any **Internet of Things (IoT)** devices:

- TV
- Thermometers
- Speakers
- Lights
- Smart watches
- Refrigerator

### Clients and Servers

- Client initiates requests, servers respond.
- This is relative to a specific communication.

```
Laptop (client) ---- request ----> www.site.com (server)
Laptop (client) <---- access ----- www.site.com (server)
```

- Example: a file server responding to a client.
- Servers are simply computers with software installed which respond to specific requests.

---

## IP Address (Internet Protocol)

An IP address is the **identity of each host**.

```
PC: 72.45.128.15                          www.site.com: 136.22.17.98

Request:  SRC 72.45.128.15  ->  DST 136.22.17.98
Response: SRC 136.22.17.98  ->  DST 72.45.128.15
```

- An IP consists of **32 bits**.
- Represented as **4 octets** of 0-255.
- Every octet contains a number from **0 to 255**.

```
10001000 . 00010110 . 00010001 . 01100010
   136   .    22    .    17    .    98
```

- IP addresses are **hierarchically assigned**.

**Example:**

| | New York | London |
|---|----------|--------|
| Whole site | 10.20.X.X | 10.30.X.X |
| Sales | 10.20.55.X | 10.30.55.X |
| Engineering | 10.20.66.X | 10.30.66.X |
| Marketing | 10.20.77.X | 10.30.77.X |

---

## Network

A network is what **transports traffic between hosts**.

- Anytime 2 hosts are connected, you have a network.

**Before networks:**

- Transferring data between hosts required portable media (disks, thumb drives, etc.).

**Key points:**

- Logical grouping of hosts which require similar connectivity.
- Networks can contain other networks.
- Networks can contain sub-networks or **subnets**.

**Examples of networks** (all connected through the Internet):

- Home Wi-Fi
- Coffee shop
- ACME Inc. (London, Tokyo)
- School (Classroom 1, Classroom 2, Classroom 3)

---

## Repeater

Repeaters **regenerate signals**.

- Data crossing a wire decays as it travels.
- Sometimes a signal in one host can't share data with another host because of a large distance. That's why a repeater is used.
- Allows communication across greater distances.
- Connecting hosts directly to each other doesn't scale.

---

## Hubs

Hubs are simply **multi-port repeaters**.

- Facilitates scaling communication between additional hosts.
- Everyone receives everyone else's data.

---

## Bridges

- Sit between hub-connected hosts.
- Bridges only have **two ports**.
- Bridges learn which hosts are on each side.

---

## Switch

- Switches are a **combination of hubs and bridges**.
- Have **multiple ports**.
- Learn which hosts are on each port.
- Hosts on a network share the same IP address space.
- A network is a grouping of hosts which require similar connectivity.

**Example network:** `192.168.1.X` with hosts `.11`, `.22`, `.33`, `.44`, `.55`, `.66` connected to one switch.

---

## Routers

Routers facilitate **communication between networks**.

- Provide a traffic control point (security, filtering, redirecting).
- Traditionally, switches could not perform such filtering.
- Routers learn which networks they are attached to. These are known as **routes**, stored in a **routing table**.
- **Routing table:** all networks a router knows about.
- Have IP addresses in the networks they are attached to.
- **Gateway:** each host's way out of their local network.
- Create the hierarchy in networks and the entire internet.

**Example:**

```
Network 172.16.20.X  <--[.1] Router [.254]-->  Network 172.16.30.X
                              |
                          Internet

Host IP address:  172.16.20.33
Default gateway:  172.16.20.1
```

**Hierarchy example:** the Internet connects New York (Sales, Marketing) and Tokyo (Sales, Engineering), each through routers.

---

## Other Network Devices

There are many other network devices:

- Access Points
- Firewalls
- Load Balancers
- Virtual Switches
- Layer 3 Switches
- IDS / IPS
- Proxies
- Virtual Routers

All of them perform **routing and/or switching**.
