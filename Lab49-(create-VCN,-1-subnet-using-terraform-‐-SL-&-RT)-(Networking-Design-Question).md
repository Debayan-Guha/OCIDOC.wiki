# OCI Networking Design Question

You are designing the networking for a **new Spoke VCN** in Oracle Cloud Infrastructure (OCI).

The Network Team has allocated **10.0.0.0/16** exclusively for all OCI networking. This is the **maximum address space (hard limit)** available for OCI, and **not all of it should be consumed by a single Spoke VCN**, as additional Spoke VCNs will need to be created in the future.

CIDR reserved for **Hub VCN**

- **Hub VCN:** `10.0.0.0/24`

Your task is to design the IP addressing for **one Spoke VCN** while ensuring **no CIDR overlap** with the Hub VCN or any future Spoke VCNs.

**Requirements**

1. Create a **Spoke VCN** with enough IP address space to support approximately **256 IP addresses**.
2. Within the Spoke VCN, create:
   - **Application Private Subnet** capable of hosting **60 instances**.
   - **Future Subnet 1:** Reserve IP address space for a future subnet capable of supporting **30 IP addresses**. The CIDR block should be planned and allocated now to avoid future IP conflicts and network redesign.
   - **Future Subnet 2:** Reserve IP address space for a future subnet capable of supporting **20 IP addresses**. The CIDR block should be planned and allocated now to ensure scalability and prevent CIDR overlap in future deployments.
3. Create the required **Route Tables**, but **do not add any route rules** at this stage.
4. Create the required **Security Lists**. Add only the ICMP rules required for basic network connectivity testing.
5. Ensure:
   - The Spoke VCN CIDR **does not overlap** with the existing Hub VCN (`10.0.0.0/24`).
   - The design leaves sufficient address space within the reserved `10.0.0.0/16` range for additional Spoke VCNs in the future.
   - No CIDR overlap occurs anywhere in the design.





---






# OCI Spoke VCN Planning Approach

## **Step 1:** Understand the Requirements

First, list all the given information.

| Item | Value |
|------|------|
| Reserved OCI CIDR | `10.0.0.0/16` |
| CIDR reserved for Hub VCN | `10.0.0.0/24` |
| New Spoke VCN Required | Yes |
| Spoke Capacity | Approximately 256 IP addresses |
| Application Private Subnet | 60 instances |
| Future Subnet 1 | 30 IP addresses |
| Future Subnet 2 | 20 IP addresses |
| Route Tables | Create only (no route rules) |
| Security List | Create only (ICMP rules for basic connectivity testing only) |


## **Step 2:** Analyze the Reserved CIDR

The network team has reserved **10.0.0.0/16** for the entire OCI environment.

> **Important:** This `/16` CIDR is **not** intended for a single VCN. It is reserved for all current and future OCI networking resources.

Therefore, the address space should be divided among multiple VCNs.

Example:

```text
10.0.0.0/16

├── Hub VCN
├── Spoke VCN-1
├── Spoke VCN-2
├── Spoke VCN-3
├── Spoke VCN-4
└── Future Spoke VCNs
```

The first planning decision is:

> **How much CIDR should be allocated to one Spoke VCN?**



## **Step 3:** Determine the Spoke VCN CIDR

The requirement states that the Spoke VCN should support approximately **256 IP addresses**.

A `/24` network provides **256 total IP addresses**, making it an appropriate choice.

CIDR reserved for Hub VCN:

```text
10.0.0.0/24
```

Since overlap is not allowed, select the next available `/24`.

Proposed allocation:

```text
Hub VCN
10.0.0.0/24

↓

Spoke VCN
10.0.1.0/24
```

This satisfies:

- No overlap
- Adequate address space
- Room for additional Spoke VCNs




## **Step 4:** Resource Naming


| Resource Type | Variable map key | Display name |
| :--- | :--- | :--- |
| VCN | flipkart_dev_spoke1_vcn1_key | flipkart_dev_spoke1_vcn1 |
| Subnet | flipkart_dev_spoke1_vcn1_app_private_subnet1_key | flipkart_dev_spoke1_vcn1_app_private_subnet1 |
| Route Table | flipkart_dev_spoke1_vcn1_private_subnet_rt_key | flipkart_dev_spoke1_vcn1_private_subnet_rt |
| Security List | flipkart_dev_spoke1_vcn1_app_private_subnet1_sl_key | flipkart_dev_spoke1_vcn1_app_private_subnet1_sl |
| Security List egress rules key | flipkart_dev_spoke1_vcn1_app_private_subnet1_sl_egress_rules_key | (n/a — used as key) |
| Security List ingress rules key | flipkart_dev_spoke1_vcn1_app_private_subnet1_sl_ingress_rules_key | (n/a — used as key) |





## **Step 5:** Plan the Subnets Using Variable Length Subnet Masking **(VLSM)**

Now design the subnets inside the Spoke VCN.

Spoke VCN:

```text
10.0.1.0/24
```

**Calculate the required subnet sizes.**

- ***Application subnet → 60 or upto 62 hosts approx***

Required hosts:

```text
60
```

Subnet options:

| CIDR | Total IP Addresses | Suitable |
|------|-------------------:|---------|
| /27 | 32 | ❌ |
| /26 | 64 | ✅ |

**Selected Subnet:**

```text
10.0.1.0/26
```
<img width="869" height="397" alt="image" src="https://github.com/user-attachments/assets/0f8e3669-2ab1-46a1-b0e7-50b19d0fe398" />



- ***Future subnet 1 → 30 hosts***

Required hosts:

```text
30
```

Subnet options:

| CIDR | Usable Hosts | Suitable |
|------|-------------:|---------|
| /28 | 16 | ❌ |
| /27 | 32 | ✅ |

Selected subnet:

```text
10.0.1.64/27
```
<img width="869" height="397" alt="image" src="https://github.com/user-attachments/assets/ca371919-f9ba-438f-b197-0ad1e37784e8" />



- ***Future subnet 2 → 20 hosts***

Required hosts:

```text
20
```

Subnet options:

| CIDR | Usable Hosts | Suitable |
|------|-------------:|---------|
| /28 | 14 | ❌ |
| /27 | 30 | ✅ |

Selected subnet:

```text
10.0.1.96/27
```
<img width="829" height="404" alt="image" src="https://github.com/user-attachments/assets/b253e7af-2dbe-4bbb-8d35-7479727f0f61" />



---

**Note: Why is a `/27` selected for both 20 and 30 host requirements?**

CIDR subnet sizes are fixed and are always allocated in powers of two. You cannot create a subnet with an arbitrary size such as **20** or **30** IP addresses.

Available subnet sizes include:

| CIDR | Total IP Addresses |
|------|-------------------:|
| /30 | 4 |
| /29 | 8 |
| /28 | 16 |
| /27 | 32 |
| /26 | 64 |
| /25 | 128 |

Notice that there is **no CIDR block** that provides exactly **20** or **30** IP addresses.

Therefore, subnet planning follows this principle:

**Choose the smallest CIDR block that can accommodate the required number of hosts.**

Applying this rule:

- **Requirement: 20 hosts**
  - `/28` provides **16 IP addresses**, which is insufficient.
  - Therefore, select **`/27`**, which provides **32 IP addresses**.

- **Requirement: 30 hosts**
  - `/28` provides **16 IP addresses**, which is insufficient.
  - Therefore, select **`/27`**, which provides **32 IP addresses**.

As a result, both future subnets are allocated using a **`/27`** CIDR block, even though one requires **20 hosts** and the other **30 hosts**. This ensures that each subnet has sufficient address space while using the smallest possible subnet size.

---


## **Step 6:** Verify Remaining Address Space

After allocating the required subnets:

```text
10.0.1.0/24 (Range: 10.0.1.0 - 10.0.1.255 | Total: 256 IP addresses)

├── 10.0.1.0/26      (Range: 10.0.1.0   - 10.0.1.63  | Total: 64 IP addresses)  → Application Subnet
├── 10.0.1.64/27     (Range: 10.0.1.64  - 10.0.1.95  | Total: 32 IP addresses)  → Future Subnet 1
├── 10.0.1.96/27     (Range: 10.0.1.96  - 10.0.1.127 | Total: 32 IP addresses)  → Future Subnet 2
└── Remaining Free Address Space
    (Range: 10.0.1.128 - 10.0.1.255 | Total: 128 IP addresses)
```


## **Step 7:** Plan Route Tables , Security List

The requirement specifies:

- Create the required Route Tables, but do not add any Route Rules at this stage.
- Create the required Security List and configure only the ICMP rules required for basic network connectivity testing.

Additional route rules and security rules can be configured later as the networking architecture and application requirements evolve.

---

# Final Planned Network

| Resource | CIDR |
|----------|------|
| Reserved OCI Network | `10.0.0.0/16` |
| Hub VCN | `10.0.0.0/24` |
| Spoke VCN | `10.0.1.0/24` |
| Application Private Subnet | `10.0.1.0/26` |
| Future Subnet 1 | `10.0.1.64/27` |
| Future Subnet 2 | `10.0.1.96/27` |
| Route Tables | Create only (No Route Rules) |
| Security List | Create only (ICMP rules for basic connectivity testing only) |

| Resource Type | Variable map key | Display name |
| :--- | :--- | :--- |
| VCN | flipkart_dev_spoke1_vcn1_key | flipkart_dev_spoke1_vcn1 |
| Subnet | flipkart_dev_spoke1_vcn1_app_private_subnet1_key | flipkart_dev_spoke1_vcn1_app_private_subnet1 |
| Route Table | flipkart_dev_spoke1_vcn1_private_subnet_rt_key | flipkart_dev_spoke1_vcn1_private_subnet_rt |
| Security List | flipkart_dev_spoke1_vcn1_app_private_subnet1_sl_key | flipkart_dev_spoke1_vcn1_app_private_subnet1_sl |
| Security List egress rules key | flipkart_dev_spoke1_vcn1_app_private_subnet1_sl_egress_rules_key | (n/a — used as key) |
| Security List ingress rules key | flipkart_dev_spoke1_vcn1_app_private_subnet1_sl_ingress_rules_key | (n/a — used as key) |


***VCN***

<img width="573" height="341" alt="image" src="https://github.com/user-attachments/assets/57425fe5-868d-4ca1-b9f8-14bfb3b1a6b6" />

***SL***

<img width="781" height="202" alt="image" src="https://github.com/user-attachments/assets/450dc16a-2d1f-45bb-83e9-93ab414421b6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f8856b56-f84f-4c03-9748-eefa63ad2250" />

***RT***

<img width="717" height="318" alt="image" src="https://github.com/user-attachments/assets/cecf4788-6304-4795-b6b2-95330f0d51c8" />

***SUBNET***

<img width="869" height="325" alt="image" src="https://github.com/user-attachments/assets/374dfdfa-2cf4-4e82-ac1e-7f97defc3824" />



---

# Planning Methodology

Before implementing any cloud network, follow this planning sequence:

1. Understand all requirements and constraints.
2. Identify the available address space.
3. Select a non-overlapping VCN CIDR.
4. Resource naming
5. Calculate subnet sizes using VLSM based on host requirements.
6. Allocate subnet CIDRs while preserving space for future growth.
7. Plan networking components (Route Tables, Security Lists/NSGs, Gateways).
8. Validate the entire design to ensure:
   - No CIDR overlap
   - Efficient IP utilization
   - Scalability
   - Future expansion capability

Following this planning-first approach minimizes future network redesign and aligns with enterprise cloud networking best practices.