# How route table works

***Part 1: Incoming Traffic (Laptop to VM)***
```
[ Your Laptop ] 
     │
     │ (You SSH to 130.61.173.220)
     ▼
[ Internet ] 
     │
     │ (Traffic arrives at OCI)
     ▼
[ Internet Gateway (IGW) ] ----------- This is the "Front Door" to your VCN.
     │
     │ (IGW looks up the Destination: 130.61.173.220). The IGW's only job is Destination NAT (DNAT) . It looks up the public IP in a hidden               
     |  table and instantly rewrites the packet's destination from the public IP to the private IP before forwarding it to the Route Table.
     ▼
[ Route Table (hub_vcn_rt) ] The Route Table does not see the public IP (130.61.173.220). It only sees the private IP (10.0.1.39).
     │
     │ (Rule found: 10.0.1.0/24 → Local)
     │ (This rule is for INSIDE the VCN)
     ▼
[ Subnet (10.0.1.0/24) ] 
     │
     │ (Traffic delivered to your instance)
     ▼
[ hub_vm (10.0.1.39) ] ✅ SSH Successful.
     
```

**Step 1: The Internet Gateway Translates the Address.**

When your laptop sends an SSH packet to 130.61.173.220, it arrives at the OCI Internet Gateway (IGW) .

The IGW's only job is Destination NAT (DNAT) . It looks up the public IP in a hidden table and instantly rewrites the packet's destination from the public IP to the private IP before forwarding it to the Route Table.

- Packet BEFORE the IGW: Destination = 130.61.173.220
- Packet AFTER the IGW: Destination = 10.0.1.39

**Step 2: The Route Table Only Sees the Private IP**

The Route Table is located inside your VCN, after the IGW. It receives the packet that has already been translated.

- The Route Table looks at the Destination: 10.0.1.39.
- It checks its rules.
- It finds the rule: 10.0.1.0/24 → Local.
- It delivers the packet directly to your instance.

---

***Part 2: Outgoing Traffic (VM to Internet)***
```
[ hub_vm (10.0.1.39) ] 
     │
     │ (Tries to reach 130.61.2.144:443)
     │ (Instance says: "I need to leave the subnet")
     ▼
[ Route Table (hub_vcn_rt) ] <-------- *** THIS IS THE RULE YOU MUST CHECK ***
     │
     │ ┌─────────────────────────────────────────────────────────┐
     │ │ Does a rule exist for 0.0.0.0/0 (any internet traffic)? │
     │ └─────────────────────────────────────────────────────────┘
     │
     ├─── **YES (Rule Found)** ───► [ Internet Gateway (IGW) ] ───► [ Internet ] ───► [ Oracle Auth Server ] ✅ SUCCESS
     │
     └─── **NO (Rule Missing)** ───► [ Traffic is DROPPED ] ❌ TIMEOUT ERROR (This is your problem)
```


**Step 1: The Route Table Checks the Destination IP.**

When your VM sends a packet to 130.61.2.144:443 (Oracle Auth Server), the packet first hits the Route Table.

The Route Table looks at the Destination IP: 130.61.2.144.

- Is this IP inside my VCN? 130.61.2.144 is NOT in 10.0.0.0/16 (your VCN's range).
- Therefore, this is internet-bound traffic.

The Route Table then asks: "Do I have a rule for internet traffic?"

- It looks for a rule with Destination 0.0.0.0/0 (which means "any IP address on the internet").
- If found: The packet is forwarded to the Internet Gateway.
- If NOT found: The packet is DROPPED immediately, and you get i/o timeout.

**Step 2: The Internet Gateway Translates the Source IP.**

Once the packet reaches the Internet Gateway (IGW), the IGW performs Source NAT (SNAT) .

The IGW rewrites the packet's SOURCE IP from the private IP to the public IP. This is required because the internet does not know how to route back to a private IP (10.0.1.39).

- Packet BEFORE the IGW: Source = 10.0.1.39 (private), Destination = 130.61.2.144
- Packet AFTER the IGW: Source = 130.61.173.220 (public), Destination = 130.61.2.144

**Step 3: The Response Comes Back.**

The Oracle Auth Server sends its response back to the public IP (130.61.173.220).

When the response reaches the IGW, the IGW reverses the NAT:

- Packet BEFORE the IGW: Source = 130.61.2.144, Destination = 130.61.173.220
- Packet AFTER the IGW: Source = 130.61.2.144, Destination = 10.0.1.39

The Route Table then delivers the response to your VM.


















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

