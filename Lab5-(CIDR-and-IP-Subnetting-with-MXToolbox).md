# IP
An IP address (Internet Protocol address) is a unique numerical label assigned to every device connected to a network that uses the Internet Protocol for communication.

## Why 4 Octets? (Why 32 bits total?)
When IPv4 was designed in the early 1980s, **32 bits** allowed for about:
- **4.3 billion unique addresses** (`2³²`)
At the time, this seemed like an **almost infinite number** for a research network.

An IPv4 address (the kind with 4 dots) is a **32-bit number** split into **4 groups of 8 bits (octets)**.
- Total bits: `8 + 8 + 8 + 8 = 32 bits`
```
| Octet 1  | Octet 2  | Octet 3  | Octet 4  |
|----------|----------|----------|----------|
| 8 bits   | 8 bits   | 8 bits   | 8 bits   |
| 00000000 | 00000000 | 00000000 | 00000000 |
| to       | to       | to       | to       |
| 11111111 | 11111111 | 11111111 | 11111111 |
| (0–255)  | (0–255)  | (0–255)  | (0–255)  |

Each octet = 256 values  
Total IPv4 addresses = 2³² ≈ 4.3 billion
```
## What the 4 Octets Actually Mean (The Deep Part)
An IPv4 address is composed of four octets (e.g., `192.168.1.50`). These are **not just four random numbers**; they are logically divided into two distinct parts:
*   **Part A: Network Portion**
    *   **Function:** Identifies **which network** you are on.
    *   **Analogy:** Think of this as your **Street Name** or **Locality**. Every device on the same local network must share this same network portion.
*   **Part B: Host Portion**
    *   **Function:** Identifies the **specific device** on that network.
    *   **Analogy:** Think of this as your specific **House Number**. No two devices on the same network can have the same host number.

> **Example:** 10.0.0.0/24 -> 1st 3 octet is network portion and last octet is the host potion. 10.0.0.0/16 -> 1st 2 octet is network portion and last 2 octet is the host potion.

## Summary: First Octet Rules

| First Octet | Name       | Size        | Use              | Example         |
|-------------|------------|------------|------------------|-----------------|
| 0           | Reserved   | -          | Default          | 0.0.0.0         |
| 1–126       | Class A    | 16M hosts  | Internet giants  | 8.8.8.8         |
| 127         | Localhost  | 1 host     | Your own PC      | 127.0.0.1       |
| 128–191     | Class B    | 65K hosts  | Large orgs       | 172.16.0.1      |
| 192–223     | Class C    | 254 hosts  | YOUR HOME        | 192.168.1.50    |
| 224–239     | Class D    | Multicast  | Streaming        | 224.0.0.1       |
| 240–255     | Class E    | Reserved   | Experiments      | 255.255.255.255 |

**Key Idea:**  
The first octet tells routers:  
*"How big is this network and how should I handle it?"*


# Subnet Mask / Masking

A subnet mask is a 32-bit numerical value used to break down a large network into smaller, customized subnetworks by splitting an IP address into two parts: the Network ID and the Host ID. By setting this boundary, masking ensures that networks are assigned only as many IP addresses as they actually need, preventing large-scale IP address wastage.

The division between **network** and **host** portions is determined by the **Subnet Mask**.

It decides **how many bits (or octets)** belong to:
  - Network
  - Host

Example:
- `192.168.1.10/24`
  - First **24 bits** → Network
  - Last **8 bits** → Host

- **Function :** It acts as a logical filter. When a device wants to send data, it uses the mask to compare its own Network id with the Destimation id.
- **The Boundary :**
  - **Inside :** If the network ids match, the destination is **inside** the local subnet, and the data is delivered directly.
  - **Outside :** If they do not match, the destination is **outside** and the data is sent to the **Default Gateway (Router)** to be forwarded else where.
```
YOUR HOME NETWORK (Mask 255.255.255.0)

┌─────────────────────────────────────────────────────────────┐
│                    YOUR NETWORK                             │
│                  192.168.1.0/24                             │
│                    (Restricted Zone)                        │
│                                                             │
│   ┌──────┐    ┌──────┐    ┌──────┐    ┌──────┐            │
│   │Phone │    │Laptop│    │ TV   │    │Printer│           │
│   │.50   │    │.100  │    │.120  │    │.30   │            │
│   └──┬───┘    └──┬───┘    └──┬───┘    └──┬───┘            │
│      │           │           │           │                  │
│      └───────────┼───────────┼───────────┘                  │
│                  │           │                              │
│              ┌───┴───────────┴───┐                          │
│              │     ROUTER        │                          │
│              │   192.168.1.1     │                          │
│              └─────────┬─────────┘                          │
│                        │                                    │
└────────────────────────┼────────────────────────────────────┘
                         │
                    ═════╪═════  (THE BOUNDARY)
                         │
                    ┌────┴────┐
                    │ INTERNET│
                    └────┬────┘
                         │
                    ┌────┴────┐
                    │ Google  │
                    │ 8.8.8.8 │
                    └─────────┘

RESTRICTION: Devices inside CANNOT talk directly to devices outside.
             They MUST go through the router (gateway).
```

## 3 things mask restrict
- **Restrict Direct Communication :**
```
WITH SAME NETWORK (mask says YES):
192.168.1.50 → 192.168.1.100
             ↓
Allowed to talk DIRECTLY (no router needed)

WITH DIFFERENT NETWORK (mask says NO):
192.168.1.50 → 8.8.8.8
             ↓
RESTRICTED! Must go through ROUTER first
```
- **Restrict Broadcast Domain :**
```
Broadcast to 192.168.1.255:

┌─────────────────┐
│ YOUR NETWORK    │ ← All devices receive it
│ 192.168.1.x     │
└─────────────────┘

┌─────────────────┐
│ NEIGHBOR NETWORK│ ← Does NOT receive it (RESTRICTED!)
│ 192.168.2.x     │
└─────────────────┘

Mask RESTRICTS broadcast to ONLY your network.
```
- **Restrict Who Can See Whom :**
```
Mask 255.255.255.0 creates a WALL:

YOUR NETWORK              NEIGHBOR NETWORK
192.168.1.x               192.168.2.x
┌──────────┐              ┌──────────┐
│ Device A │              │ Device B │
│  .50     │              │  .50     │
└────┬─────┘              └────┬─────┘
     │                         │
     │  CANNOT see each other  │
     │  (restricted by mask)   │
     └─────────┬───────────────┘
               │
          ┌────┴────┐
          │ ROUTER  │ ← Must go through router
          └─────────┘    to communicate
```

## Without Mask = No Restriction = Chaos

```
NO MASK (Imagine):

Your phone thinks EVERY IP is on its network:

See 192.168.1.100 → "On my network! Send directly"
See 8.8.8.8      → "On my network! Send directly"
See 1.1.1.1      → "On my network! Send directly"

PROBLEMS:
1. Your phone would try to send directly to Google (impossible)
2. Your phone would ignore the router (no internet)
3. Every device would try to talk to every other device (network collapse)
4. No privacy (no restriction between networks)

MASK fixes this by creating a RESTRICTION boundary.
```
## Why mask from left to right only?
The mask is left-to-right because the internet was designed to read IP addresses from LEFT (network) to RIGHT (host), just like we read anything else.

## Example
```
MASK = A FILTER that says "IGNORE these numbers"

255 = KEEP this number (compare it)
0   = IGNORE this number (don't compare)

255.255.255.0 = Keep first 3 numbers, ignore the last
255.0.0.0     = Keep first number only, ignore the rest
255.255.0.0   = Keep first 2 numbers, ignore the rest
```
```
Your IP:      10.5.20.100
Your Mask:    255.255.0.0  (keep first 2 numbers)

You keep:     10.5

You talk directly to: Any IP starting with 10.5
You send to router:   Any other IP (10.6.x.x, 192.168.x.x, 8.8.8.8)
```





# CIDR (Classless Inter Domain Routing)
CIDR is just a SHORTHAND way to write the subnet mask.

Instead of writing 255.255.255.0, you write /24.

 ***Table***

| Mask              | CIDR | How many "1"s |
|-------------------|------|---------------|
| 255.0.0.0         | /8   | 8 ones        |
| 255.255.0.0       | /16  | 16 ones       |
| 255.255.255.0     | /24  | 24 ones       |
| 255.255.255.255   | /32  | 32 ones       |

## Rule to remember
```
CIDR number = How many bits are LOCKED (network part)

/24 = 24 bits locked, 8 bits free (256 IPs)
/16 = 16 bits locked, 16 bits free (65,536 IPs)
/8  = 8 bits locked, 24 bits free (16 million IPs)

Higher CIDR number = Smaller network
Lower CIDR number = Larger network
```
## How to Read CIDR
```
/24 = "The first 24 bits (3 octets) are the network"

192.168.1.50/24
└─────┬─────┘ └┬┘
   IP        CIDR
             (first 3 octets = network)

/16 = "The first 16 bits (2 octets) are the network"

172.16.45.100/16
└──┬──┘ └──┬──┘
  Net    Host
```

## Example
```
OLD WAY: "My IP is 192.168.1.50 with subnet mask 255.255.255.0"

CIDR WAY: "My IP is 192.168.1.50/24"

Same exact meaning. Just shorter.
```

