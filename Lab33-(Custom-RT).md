# How route table works

***Part 1: Incoming Traffic (Laptop to VM)***

```text
[ Your Laptop ]
     │
     │ (You SSH to 130.61.173.220)
     │ (Laptop Public IP = 203.0.113.50)
     ▼
[ Internet ]
     │
     │ (Traffic arrives at OCI)
     ▼
[ Internet Gateway (IGW) ] ----------- This is the "Front Door" to your VCN.
     │
     │ (OCI identifies that 130.61.173.220 is the public IP
     │  associated with your VM's private IP 10.0.1.39)
     ▼
[ VM VNIC ]
     │
     │ (Traffic is delivered to the specific VNIC
     │  associated with 10.0.1.39)
     ▼
[ hub_vm (10.0.1.39) ] ✅ SSH Successful.

```

**Step 1: The Internet Gateway Receives the Traffic.**

When your laptop sends an SSH packet to `130.61.173.220`, it travels through the Internet and reaches OCI through the Internet Gateway (IGW).

The packet contains:

- Source = `203.0.113.50` (Laptop's public IP)
- Destination = `130.61.173.220` (VM's public IP)
- Protocol = TCP
- Port = `22`

OCI identifies that `130.61.173.220` is associated with the VM's private IP `10.0.1.39`.

```text
130.61.173.220  →  10.0.1.39
```

**Step 2: Traffic Is Delivered to the Specific VM.**

The traffic is delivered to the VNIC associated with `10.0.1.39`.

- Destination = `10.0.1.39`
- VNIC Private IP = `10.0.1.39`
- Instance = `hub_vm`

The subnet Route Table is **not the routing hop for this inbound Internet-to-VM traffic**.

**Important:**

The Route Table is used to determine the next hop for traffic **originating from resources inside the VCN when that traffic needs to leave the current subnet/network and reach another network or destination**.

For incoming Internet traffic, the Route Table is **not used to decide which VM should receive the packet**.

---

***Part 2: Outgoing Traffic (VM to Internet)***

```text
[ hub_vm (10.0.1.39) ]
     │
     │ (Tries to reach 203.0.113.50:443)
     │ (Laptop's public IP)
     │
     │ (Instance says: "I need to leave the subnet")
     ▼
[ Route Table (hub_vcn_rt) ] <-------- *** THIS IS THE RULE YOU MUST CHECK ***
     │
     │ ┌───────────────────────────────────────────────────────────────┐
     │ │ Does a route rule match the destination IP?                  │
     │ │                                                               │
     │ │ Specific destination: 203.0.113.50/32                        │
     │ │ OR                                                            │
     │ │ Network range:       203.0.113.0/24                          │
     │ │ OR                                                            │
     │ │ Universal range:     0.0.0.0/0  (any IPv4 destination)       │
     │ └───────────────────────────────────────────────────────────────┘
     │
     ├─── **YES (Matching Rule Found)**
     │          │
     │          └──► [ Internet Gateway (IGW) ] ───► [ Internet ] ───► [ Your Laptop ] ✅
     │
     └─── **NO (No Matching Rule)**
                │
                └──► [ Traffic is DROPPED ] ❌ TIMEOUT ERROR
```

**Step 1: The Route Table Checks the Destination IP.**

When your VM sends a packet to `203.0.113.50:443` (your laptop), the packet is routed according to the subnet's Route Table.

The Route Table looks at the Destination IP: `203.0.113.50`.

The Route Table checks whether there is a matching route rule.

A route can match:

- **A specific IP:** `203.0.113.50/32`
- **A specific network range:** `203.0.113.0/24`
- **A universal range:** `0.0.0.0/0` (any IPv4 destination)

For example:

```text
203.0.113.50/32  → Internet Gateway
203.0.113.0/24   → Internet Gateway
0.0.0.0/0        → Internet Gateway
```

The Route Table uses the **most specific matching route**.

```text
203.0.113.50
      │
      ├── 203.0.113.50/32  ← Most specific
      │
      ├── 203.0.113.0/24
      │
      └── 0.0.0.0/0        ← Least specific / catch-all
```

Therefore, `0.0.0.0/0` means:

> If no more specific route matches, use this route for any IPv4 destination.

If a matching rule is found, the packet is sent to the specified next hop.

If no matching rule is found, the packet cannot be routed and the connection times out.

**Step 2: The Internet Gateway Handles the Public/Private IP Translation.**

Once the packet reaches the Internet Gateway (IGW), OCI handles the public/private IP mapping required for Internet communication.

- Packet inside the VCN: Source = `10.0.1.39`, Destination = `203.0.113.50`
- Packet on the Internet: Source = `130.61.173.220`, Destination = `203.0.113.50`

**Step 3: The Response Comes Back.**

Your laptop sends its response back to the VM's public IP.

When the response reaches OCI, the public destination is associated with the VM's private IP:

- Packet from Internet: Source = `203.0.113.50`, Destination = `130.61.173.220`
- Packet delivered to VM: Source = `203.0.113.50`, Destination = `10.0.1.39`

The response is delivered to `hub_vm`.
















---





# Steps to create custom route table

* **step 1:** click Virtual cloud networks, select your VCN, and open Route Tables.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/47e5b468-1ed7-4a04-856f-9dfebaff2b15" />

* **step 2:** Click Create Route Table to start the configuration and Click + Additional Route Rule to add a new network path.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dbdf8e9a-3518-4a61-a503-4864b580e338" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9d86a035-e276-4eb9-be86-22f09eda646a" />

***If gateway CIDR has a specific IP, only traffic destined to that exact IP address goes through the gateway. All other internet traffic is dropped because there is no default 0.0.0.0/0 route to catch them.***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/882da1b7-553b-445e-94f2-c24d49c8da01" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0655eb85-d5db-455d-9d43-1ebc54cf2f9d" />


* **step 3:** Click Subnets on the left side of your VCN page and select the specific subnet you want to change.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/65911881-3105-4db4-961d-19d314dc270d" />

* **step 4:** Click Edit at the top of the subnet screen and select your new custom table from the Route Table dropdown.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d6c6d484-e592-4037-af0b-f9c4a3321240" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/86d69f59-1650-4a2e-a5de-84cbe6dce250" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8f3e68b6-9245-491b-98c1-2351035bc626" />

