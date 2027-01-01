# 04. ARP (Address Resolution Protocol)

**Layer:** Between OSI Layer 2 (Data Link) and Layer 3 (Network)

---

## What is ARP?

**ARP** finds the **MAC address** that belongs to a known **IPv4 address** on the local network.

- Input: an IP address (for example `192.168.1.20`).
- Output: the MAC address of that device (for example `00:1A:2B:3C:4D:5E`).

### Why is ARP needed?

- Applications use **IP addresses** to talk to other devices.
- But Ethernet delivers frames using **MAC addresses**.
- To build the frame, the sender needs the **destination MAC**, and it only knows the **destination IP**.
- ARP bridges this gap.

---

## How ARP Works (Same Network)

**Example:** PC-A (`192.168.1.10`) wants to send data to PC-B (`192.168.1.20`).

```
PC-A (192.168.1.10)          Switch          PC-B (192.168.1.20)
       |                        |                    |
       |--- ARP Request ------->|------ flood ------>|
       |   "Who has 192.168.1.20? Tell 192.168.1.10" |
       |                        |                    |
       |<------ ARP Reply ------|<-------------------|
       |   "192.168.1.20 is at MAC of PC-B"          |
```

**Step by step:**

1. PC-A checks its **ARP cache**. If the MAC of PC-B is not there, it sends an ARP request.
2. **ARP Request** is a **broadcast**: destination MAC = `FF:FF:FF:FF:FF:FF`. Every device on the network receives it.
3. Only the device that owns `192.168.1.20` (PC-B) replies. All others ignore it.
4. **ARP Reply** is a **unicast** sent directly back to PC-A, containing PC-B's MAC address.
5. PC-A **stores** this mapping in its ARP cache and sends the actual data frame.

---

## ARP Cache (ARP Table)

- A temporary table of **IP to MAC** mappings stored on each device.
- Avoids sending an ARP request every time.
- Entries **expire** after some time and are refreshed when needed.

**View the ARP cache:**

```
arp -a
```

| IP Address | MAC Address | Type |
|------------|-------------|------|
| 192.168.1.1 | 00-1A-2B-3C-4D-5E | dynamic |
| 192.168.1.20 | 00-AA-BB-CC-DD-EE | dynamic |

---

## ARP Packet Fields

| Field | Meaning |
|-------|---------|
| **Opcode** | `1` = Request, `2` = Reply |
| **Sender MAC** | MAC of the device sending the ARP message |
| **Sender IP** | IP of the device sending the ARP message |
| **Target MAC** | MAC being looked for (all zeros in a request) |
| **Target IP** | IP whose MAC is being looked for |

---

## ARP When the Destination is in a Different Network

ARP works **only inside the local network**. Broadcasts do not cross routers.

- If the destination IP is in **another network**, the host does **not** ARP for the remote device.
- Instead, it ARPs for the **default gateway** (router) and sends the frame to the router's MAC.
- The packet keeps the **final destination IP**, but the frame's destination MAC is the **router's MAC**.
- The router then ARPs on the next network to reach the next hop.

```
PC (192.168.1.10) --> Router (192.168.1.1) --> Internet --> Server (8.8.8.8)

Frame from PC:
  Destination MAC = Router's MAC
  Destination IP  = 8.8.8.8
```

---

## Security: ARP Spoofing (ARP Poisoning)

- ARP has **no authentication**. Devices trust any ARP reply they receive.
- An attacker can send **fake ARP replies** claiming "my MAC belongs to the gateway's IP".
- Victims then send their traffic to the attacker. This enables a **man-in-the-middle** attack.

**Defenses:**

- **Dynamic ARP Inspection (DAI)** on switches
- **Static ARP entries** for critical devices
- Network monitoring tools to spot duplicate or unexpected ARP replies

---

## Try It in Wireshark

Use the display filter:

```
arp
```

Things to look for:

- ARP Request: "Who has ...? Tell ..." sent to `ff:ff:ff:ff:ff:ff`
- ARP Reply: "... is at ..." sent to one device
- Opcode values 1 and 2

---

## Quick Summary

- ARP maps an **IPv4 address to a MAC address** on the local network.
- **Request = broadcast**, **Reply = unicast**.
- Results are stored in the **ARP cache** (`arp -a`).
- For remote networks, a host ARPs for the **default gateway**, not the remote device.
- ARP is **unauthenticated**, so it can be abused by **ARP spoofing**.
- IPv6 does not use ARP. It uses **NDP** (Neighbor Discovery Protocol).
