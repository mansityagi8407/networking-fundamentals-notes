# 03. Ethernet and MAC Addresses

**Layer:** OSI Layer 2 (Data Link), with some Layer 1 (Physical)

---

## Ethernet

**Ethernet** is the most common technology used to connect devices in a **LAN** (Local Area Network).

- Defined by the **IEEE 802.3** standard.
- Works at **Layer 1** (cables, signals) and **Layer 2** (frames, MAC addresses).
- Used over copper cables (twisted pair), fiber optic cables and more.
- Delivers data between devices on the **same network**.

---

## MAC Address

A **MAC address** (Media Access Control address) is the unique hardware address of a **network interface card (NIC)**.

- Also called **physical address** or **hardware address**.
- **48 bits** long = **6 bytes**.
- Written as **12 hexadecimal digits**.
- Works at **Layer 2**.

**Format examples:**

```
00:1A:2B:3C:4D:5E
00-1A-2B-3C-4D-5E
001A.2B3C.4D5E
```

### Structure of a MAC address

```
00:1A:2B  :  3C:4D:5E
|________|   |________|
   OUI        Device-specific
(24 bits)       (24 bits)
```

- **OUI** (Organizationally Unique Identifier): first 24 bits, identifies the **manufacturer**.
- **Last 24 bits:** assigned by the manufacturer to the specific device.
- Normally burned into the NIC by the manufacturer (it can be changed in software).

### Types of MAC addresses

| Type | Meaning | Example |
|------|---------|---------|
| **Unicast** | One specific device | `00:1A:2B:3C:4D:5E` |
| **Broadcast** | All devices on the network | `FF:FF:FF:FF:FF:FF` |
| **Multicast** | A group of devices | Starts with `01:00:5E` (IPv4 multicast) |

---

## Ethernet Frame

At Layer 2, data is placed inside a **frame**.

```
+----------+-----+-------------+------------+-----------+-----------------+-----+
| Preamble | SFD | Destination | Source     | EtherType | Payload (Data)  | FCS |
| 7 bytes  | 1 B | MAC 6 bytes | MAC 6 bytes| 2 bytes   | 46-1500 bytes   | 4 B |
+----------+-----+-------------+------------+-----------+-----------------+-----+
```

| Field | Purpose |
|-------|---------|
| **Preamble + SFD** | Helps the receiver synchronize and marks the start of the frame |
| **Destination MAC** | Who the frame is for |
| **Source MAC** | Who sent the frame |
| **EtherType** | Tells what is inside the payload (for example IPv4 or IPv6) |
| **Payload** | The data, such as an IP packet |
| **FCS** | Frame Check Sequence, used to detect errors |

- Maximum payload is **1500 bytes**. This is the **MTU** (Maximum Transmission Unit).

---

## How a Switch Uses MAC Addresses

A switch keeps a **MAC address table** (also called CAM table) that maps each **MAC address to a port**.

1. **Learning:** when a frame arrives, the switch reads the **source MAC** and records it against the incoming port.
2. **Forwarding:** the switch looks up the **destination MAC** in the table and sends the frame only out of that port.
3. **Flooding:** if the destination MAC is **unknown**, or the frame is a **broadcast**, the switch sends it out of **all ports except the one it arrived on**.

```
PC-A ---[port 1]--+
PC-B ---[port 2]--+-- Switch
PC-C ---[port 3]--+

MAC Table:
Port 1 -> MAC of PC-A
Port 2 -> MAC of PC-B
Port 3 -> MAC of PC-C
```

**Hub vs Switch:** a hub sends data to everyone, a switch sends it only to the right device.

---

## MAC Address vs IP Address

| | MAC Address | IP Address |
|---|-------------|------------|
| **Layer** | Layer 2 (Data Link) | Layer 3 (Network) |
| **Size** | 48 bits | 32 bits (IPv4) |
| **Type** | Physical address | Logical address |
| **Scope** | Within the local network | Across networks, end to end |
| **Changes?** | Changes at every hop | Stays the same from source to destination (unless NAT is used) |

> **Key idea:** the IP address says *where the data finally needs to go*. The MAC address says *who gets it on the next hop*.

---

## Quick Summary

- Ethernet connects devices in a LAN and works at Layers 1 and 2.
- A MAC address is **48 bits (6 bytes)**, written in **hexadecimal**.
- First half = manufacturer (**OUI**), second half = device.
- Broadcast MAC = `FF:FF:FF:FF:FF:FF`.
- An Ethernet frame carries **destination MAC, source MAC, EtherType, payload and FCS**.
- A switch **learns** source MACs, **forwards** using destination MACs and **floods** when the destination is unknown.
