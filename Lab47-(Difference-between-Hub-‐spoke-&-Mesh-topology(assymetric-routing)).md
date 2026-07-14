# Mesh

Every network connects directly to every other network. No central hub.

example

Instead of going through Delhi (Hub):
```txt

         Kolkata
        /   |   \
       /    |    \
Mumbai -----+---- Chennai
       \    |    /
        \   |   /
         Hyderabad
```
Now you can fly:
- Kolkata → Chennai = Direct
- Mumbai → Hyderabad = Direct
- Chennai → Mumbai = Direct
No need to go through Delhi.


**Symmetric Routing**
```txt
Laptop ---> Router A ---> Server
Laptop <--- Router A <--- Server (ACK/Response)
```
The request and the ACK/response both pass through Router A.

**Asymmetric Routing**

Request:
```txt
Laptop ---> Router A ---> Server
```
ACK/Response:
```txt
Laptop <--- Router B <--- Server
```
Notice:
- The request goes through Router A.
- The ACK/response comes back through Router B.

Different paths = Asymmetric Routing.

**Why is this a problem?**

***1. Firewall Issues***

Firewall Rule: Allow traffic from 10.0.0.1 to 10.0.0.2

```txt
Request:  10.0.0.1 → Firewall → 10.0.0.2 ✓ (Allowed)
Response: 10.0.0.2 → Router → 10.0.0.1 ✗ (Dropped!)
          ↑
    (Firewall never saw the response)
```
This can cause the firewall or NAT device to drop packets or fail the connection

***2. Stateful Inspection Fails***

- Firewall tracks connection state
- Response goes a different way
- Firewall thinks it's new, unauthorized traffic
- Response gets dropped

***3. Debugging Becomes Hard***

- Different paths in logs
- Hard to trace issues

**Hop**

A hop is simply one router (or Layer 3 device) that a packet passes through on its way from the source to the destination.
```txt
Laptop ---- Router A ---- Router B ---- Router C ---- Server
```
Here the packet travels through:
```txt
Router A → Hop 1
Router B → Hop 2
Router C → Hop 3
```
So the destination is 3 hops away.

How do we see hops On Linux?
```bash
traceroute google.com
```
output:
```txt
1  192.168.1.1
2  10.10.0.1
3  203.0.113.5
4  142.251.40.110
```
This means the packet passed through 4 hops before reaching the destination.


# Routing

 The process of moving data packets from one network to another.

## Static Routing

Routes are manually configured by an administrator and never change unless manually updated.
```txt
Route: 10.0.0.0/24 → Next Hop: 192.168.1.1
(This route stays forever until someone changes it)
```

**Advantage vs Disadvantage**

| Advantages | Disadvantages |
| :--- | :--- |
| **Simple to configure** <br> Ideal for small networks without the need for complex protocol setups. | **Doesn't adapt to network changes** <br> Traffic cannot automatically find a new path if a link changes. |
| **No overhead on routers** <br> Saves router CPU, memory, and bandwidth since no update packets are sent. | **Manual updates needed** <br> Every single change requires administrative intervention to keep routes accurate. |
| | **Doesn't handle failures** <br> Provides zero automatic redundancy; traffic drops completely if a connection fails. |


## Dynamic Routing

Routers automatically discover routes and adapt to network changes in real-time.
```txt
Router: "I see a path to 10.0.0.0/24 through Router A"
(5 seconds later)
Router: "Router A is down! I'll use Router B instead"
```

**Advantage vs Disadvantage**

| Advantages | Disadvantages |
| :--- | :--- |
| **Automatically adapts to failures** <br> Reroutes traffic along alternative paths without network downtime if a link goes down. | **Uses more router CPU/memory** <br> Running routing algorithms and processing incoming updates taxes hardware resources. |
| **Load balances across multiple paths** <br> Distributes network traffic across multiple valid routes to optimize bandwidth. | **More complex to configure** <br> Setting up protocol parameters, timers, and area boundaries requires advanced engineering knowledge. |
| **No manual updates needed** <br> Routers discover changes and update their routing tables independently without administrative intervention. | |


**Common Dynamic Routing Protocols**

| Protocol | Type | Best For | Example Use |
| :--- | :--- | :--- | :--- |
| **OSPF** | Link-State | Enterprise networks | Internal company networks |
| **BGP** | Path-Vector | Internet/Global networks | Connecting to cloud providers |
| **EIGRP** | Distance-Vector (Hybrid) | Cisco networks | Enterprise networks with Cisco |
| **RIP** | Distance-Vector | Small networks | Very small networks (mostly legacy) |



---


# SDN

SDN (Software-Defined Networking) is an architectural approach to networking that decouples the network's control logic (control plane) from the underlying physical hardware (data plane), centralizing network intelligence in a software controller. This enables programmatic control, automation, and abstraction of the network infrastructure through open APIs and standardized interfaces.

```txt
SDN Network:

    ┌─────────────────────────────┐
    │   SDN Controller (Brain)    │ ← One place
    │   Manages ALL networks      │   to control
    └─────────────────────────────┘    everything
                │
        ┌───────┼───────┐
        │       │       │
    ┌───▼───┐ ┌─▼───┐ ┌─▼────┐
    │Switch │ │Switch│ │Router│ ← Devices just
    │1      │ │ 2    │ │ 3    │   follow orders
    └───────┘ └──────┘ └──────┘

One brain tells all devices what to do
```

Dynamic Routing is a FEATURE inside SDN
```txt
    ┌─────────────────────────────────────┐
    │         SDN Architecture            │
    │      (OCI Control Plane)            │
    │                                      │
    │  ┌──────────────────────────┐      │
    │  │  Features Inside SDN:    │      │
    │  │                          │      │
    │  │  1. VCN Creation        │      │
    │  │  2. Subnet Management   │      │
    │  │  3. Security Policies    │      │
    │  │  4. DYNAMIC ROUTING ◄───┤      │
    │  │  5. Load Balancing      │      │
    │  │  6. Firewall Management  │      │
    │  │  7. Monitoring          │      │
    │  └──────────────────────────┘      │
    └─────────────────────────────────────┘

Dynamic Routing is just ONE feature inside SDN
```



---


# Hub and Spoke

A network topology where one central network (Hub) connects to multiple branch networks (Spokes). Spokes cannot communicate directly with each other - all traffic must pass through the Hub.

example

```txt
                    Kolkata Branch
                         |
                         |
    Mumbai Branch ---- Head Office (Hub) ---- Chennai Branch
                         |
                         |
                    Hyderabad Branch
```
Scenario: Kolkata wants to access a file in Chennai

Path: Kolkata → Head Office → Chennai

**Why not direct?** Because the Hub controls all routing and security


**Hub-and-Spoke in OCI** 

Important: VCN vs Compartment
```txt
OCI Tenancy
│
├── Compartment: Networking
│     └── Hub VCN (Central Network)
│
├── Compartment: Production
│     └── Production Spoke VCN
│
├── Compartment: Development
│     └── Development Spoke VCN
│
└── Compartment: Testing
│     └── Testing Spoke VCN
```
Key Point:
- Compartment = Logical container for organizing resources (like a folder)
- VCN = Actual network (Virtual Cloud Network)
- Spoke = A VCN, NOT a compartment!

**OCI Network Topology**
```txt
                    Production Spoke VCN
                           |
                           |
    Dev Spoke VCN ---- Hub VCN ---- Test Spoke VCN
                           |
                           |
                    On-Premises Network
```


**1. Do Spokes Need a Hub?**

Answer: NO! A spoke VCN works perfectly on its own.

**When No Hub is Needed**

```txt
Production VCN        Development VCN        Testing VCN
     |                      |                      |
  [Apps]                [Apps]                 [Apps]
     |                      |                      |
  Internet              Internet               Internet
```
Each VCN has:
- Its own compute instances
- Its own subnets
- Its own route tables
- Its own internet gateway

They don't need a hub because they work independently.

**2. When a Hub IS Needed**

We connect spoke VCNs to a Hub when they need shared services like internet access, on-premises connectivity, central firewalls, or communication with other spokes. Without these requirements, spokes can work independently.

Scenario: All VCNs need:
```txt
✓ Internet Access
✓ Connect to On-Premises
✓ Central Firewall
✓ Shared DNS Server
✓ Communicate with each other
```
Solution: Create a Hub VCN with shared services

```txt
                    Production VCN
                         |
                         |
    Development VCN ---- Hub VCN ---- Testing VCN
                         |
                         |
                   On-Premises
```

**3. Why Hub is Better for Shared Services**

Without Hub (Direct Connections)
```txt
    On-Premises
    /    |    \
   /     |     \
  /      |      \
Prod    Dev    Test
VCN     VCN     VCN
```
Problems:
- 3 separate connections to on-premises
- Each VCN needs its own firewall
- Each VCN needs its own NAT Gateway
- More configuration
- Higher cost
- Harder to manage

With Hub
```txt
    On-Premises
        |
      Hub VCN
    /   |   \
   /    |    \
Prod  Dev   Test
VCN   VCN   VCN
```
Benefits:
- Only 1 connection to on-premises
- Single firewall for all VCNs
- Single NAT Gateway
- Less configuration
- Lower cost
- Easier to manage


**Key Architecture Points**

1. What's in a Spoke VCN?
```txt
Spoke VCN
├── Subnets
├── Compute Instances
├── Route Tables (routes traffic to Hub)
├── Security Lists
└── Applications
```
2. What's in a Hub VCN?
```txt
Hub VCN
├── DRG (Dynamic Routing Gateway)
├── Firewall / Security Devices
├── NAT Gateway
├── Service Gateway
├── Shared DNS
└── Route Tables (routes traffic between spokes)
```


--- 


# Benefits of Hub-and-Spoke over Mesh

| Feature | Mesh Topology | Hub-and-Spoke Topology |
| :--- | :--- | :--- |
| **Connections** | Many direct paths between all nodes | One single connection per branch to the central hub |
| **Cost** | Expensive due to high cabling/tunnel infrastructure | Cost-effective; minimal connections and shared resources |
| **Configuration** | Complex to design, build, and maintain | Easier to configure with point-to-point connections |
| **Troubleshooting** | Difficult to isolate faults among overlapping paths | Easier to isolate issues by checking individual spokes |
| **Scalability** | Poor scalability; connections grow exponentially | Easy to scale; simply add a new spoke to the hub |
| **Management** | Decentralized with no single point of governance | Centralized security, monitoring, and routing policies |










