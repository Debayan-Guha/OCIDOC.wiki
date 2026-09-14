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



