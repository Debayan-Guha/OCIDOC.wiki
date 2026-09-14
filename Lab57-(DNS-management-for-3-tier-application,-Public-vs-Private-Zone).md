# OCI Private DNS: Private Views and Zones Architecture

## 1. Core Definitions
* **Private Zone:** The static database or container that stores your DNS records (such as `A` records mapping hostnames to private IP addresses for domains like `internal.local`). 
* **Private View:** The logical container and access-control lens that links one or multiple Private Zones to a VCN, determining which networks have permission to resolve those DNS records.

## 2. Cross-Zone and Inter-VM Communication
* **Resolution via Shared Views:** Private zones do not communicate with each other directly; rather, they are bridged together by being attached to the same **Private View**.
* **Inter-VM Resolution:** When a Virtual Machine in **Zone A** needs to talk to a Virtual Machine in **Zone B**, both zones must be associated with the same Private View and linked to your VCN. 
* **Seamless Querying:** OCI's internal DNS resolver uses the shared view to resolve hostnames across both distinct zones, allowing instances to discover and communicate with each other effortlessly.



# OCI DNS: Public Zone and Private Zone

## Public DNS Zone

A **Public DNS Zone** is used to resolve domain names from the **public Internet**.

It is commonly used when a domain needs to point to a **Public IP address**.

Example:

```text
Zone: example.com

Name: [blank]
Type: A
Address: 203.0.113.10
```

Means:

```text
example.com → 203.0.113.10
```

Here, `203.0.113.10` is the **Public IP address**.

If a name is provided:

```text
Name: www
Type: A
Address: 203.0.113.10
```

Means:

```text
www.example.com → 203.0.113.10
```

So:

```text
Public DNS Zone
       ↓
Domain/Hostname
       ↓
Public IP address
```



## Private DNS Zone

A **Private DNS Zone** is used to resolve domain names **within private networks**, such as an OCI VCN.

It is commonly used for internal resources with **Private IP addresses**.

Example:

```text
Zone: internal.example.com

Name: app
Type: A
Address: 10.0.1.10
```

Means:

```text
app.internal.example.com → 10.0.1.10
```

Here, `10.0.1.10` is the **Private IP address**.

So:

```text
Private DNS Zone
       ↓
Internal Domain/Hostname
       ↓
Private IP address
```


**Remember**

```text
Public DNS Zone
→ Used for public Internet resolution
→ Usually maps domain/hostname to Public IP

Private DNS Zone
→ Used for internal/private resolution
→ Usually maps hostname to Private IP
```

**Public/Private DNS Zone is different from Public/Private Subnet.**


# DNS records

## A Record

An **A record** is used to map a domain/hostname to an **IPv4 address**.

If the **Name** field is left blank, the A record represents the **zone's root domain (apex domain)**.

If you enter a name, it creates a **hostname/subdomain** under the domain.

Example, if your zone is:

```text
example.com
```

**Name left blank**

```text
Name: [blank]
Type: A
Address: 203.0.113.10
```

Means:

```text
example.com → 203.0.113.10
```

Here, `203.0.113.10` is the **Public IP address**.

**Name provided**

```text
Name: www
Type: A
Address: 203.0.113.10
```

Means:

```text
www.example.com → 203.0.113.10
```

So:

```text
Name blank → Root/Apex domain
Name = www → Hostname/Subdomain
A Record → Domain/Hostname → Public IPv4 Address
```


## CNAME Record

A **CNAME (Canonical Name) record** is used to **point one domain/hostname to another domain/hostname**.

Example:

```text
Name: www
Type: CNAME
Target: example.com
```

Means:

```text
www.example.com → example.com
```

The CNAME does **not directly point to an IP address**. The target domain is then resolved to its IP address.

```text
www.example.com
       |
       | CNAME
       v
example.com
       |
       | A Record
       v
203.0.113.10
```


## AAAA Record

An **AAAA record works the same way as an A record, but it is used for an IPv6 address instead of an IPv4 address.**

**Name left blank**

```text
Name: [blank]
Type: AAAA
Address: 2001:db8::10
```

Means:

```text
example.com → 2001:db8::10
```

Here, the AAAA record represents the **root/apex domain**.

**Name provided**

```text
Name: www
Type: AAAA
Address: 2001:db8::10
```

Means:

```text
www.example.com → 2001:db8::10
```


## TTL (Time to Live)

**TTL (Time to Live)** defines how long the **DNS record result, such as its associated IP address**, can be cached by DNS resolvers and clients before they query the DNS server again.

TTL is measured in **seconds**.

For example:

```text
A Record:
www.example.com → 203.0.113.10

TTL: 300
```

This means the DNS resolver can cache the **associated IP address (`203.0.113.10`)** for:

```text
300 seconds = 5 minutes
```

After the TTL expires, the resolver can query the DNS server again to get the latest IP address associated with the domain.

**Remember**

```text
Low TTL  → IP address changes are reflected faster, but more DNS queries
High TTL → IP address is cached longer, fewer DNS queries, but changes take longer to reflect
```






# setting up dns - public zone

**step 1:-** 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6a720955-a523-4d24-86e5-1f799f9cfc37" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/337b8b30-c76f-4268-b2fd-404e10db4a27" />


**step 2:-** 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/28a30b61-e466-4778-b618-fd75bd3f4fd7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9e85f88a-d196-40a1-9555-b66ee95363af" />







# setting up dns - private zone

**step 1:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/da3ee26f-cfa8-4ff8-9412-453ae700dedb" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8e63272b-f0ae-4cc7-a981-04bf385662af" />

As observed directly within the Oracle Cloud Infrastructure (OCI) console under the subnet details, when the **DNS Domain Name** field displays the message *"DNS isn't enabled for this subnet,"* it indicates that automatic fully qualified domain name (FQDN) and hostname generation is entirely inactive. This limitation arises fundamentally because a `dns_label` was not provided during the initial creation phase of either the parent Virtual Cloud Network (VCN) or the subnet itself. Furthermore, OCI architecture does not permit administrators to retroactively enable, add, or modify a `dns_label` on existing VCNs or subnets once they have already been provisioned. 


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/db70be1d-b1b2-4e09-98bb-eebebe7b5ebd" />

We only need to provide the DNS label; OCI will automatically map and generate the full domain name.


**step 2:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b6d66be7-2351-43a0-884b-4ec74f07b6d0" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/91dc48a5-f349-4478-8827-05845c768c72" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/39c1dbb3-7299-4a2f-bd8f-3448e6c4bdc1" />



**step 3:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c093f491-6bb2-4b39-8aff-47bb3f97cad3" />

Now we can see the FQDN! It is automatically attached and managed by OCI. This only happens when we give a DNS label or enable DNS resolution in both the VCN and the subnet.


**step 4:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/74728aa8-ea13-4fbc-a398-9dd11d782291" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b2ad2c2e-5785-4d9d-82f0-fb560017b13b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/80f10682-8871-4ba6-9e3d-b062a7f2efb7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/56ad060b-718b-464f-9300-17fd0aa6d75a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/afe2228c-b3cc-49c5-a67a-c478481a8d26" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b878bbcb-b840-4746-8a38-502df4b84586" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3eae1aea-f4ca-40b5-9519-0e515a79cd5e" />



**step 5:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/182eb575-c4e1-45aa-ba92-669e78e02b3b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d2a43a98-81e3-451d-8a41-a305672ac421" />


When DNS labels are properly configured during the initial creation of both the VCN and its subnets, OCI automatically generates, attaches, and manages the Internal FQDNs for all compute instances. Because this native name resolution is fully automated and maintained by the cloud platform from the ground up, administrators never need to manually modify or manage private DNS records for standard instance-to-instance communication.





