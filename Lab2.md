# What is Tenancy?

A **tenancy** in Oracle Cloud Infrastructure (OCI) is a secure and isolated partition of OCI resources. It represents a logical entity that contains OCI resources like compute instances, networks, storage, and databases. 

Key characteristics of a tenancy:
- **Isolation**: Each tenancy is completely isolated from others, ensuring security and data privacy
- **Unique Identity**: Every tenancy has a unique identifier and operates as a separate account
- **Resource Management**: All OCI resources belong to a specific tenancy
- **Access Control**: Only authorized users within the tenancy can access its resources


***

# On-Prem vs Cloud

 Detailed Comparison with Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    DEPLOYMENT ARCHITECTURES                      │
└─────────────────────────────────────────────────────────────────┘

ON-PREMISES                          CLOUD
┌──────────────────┐                ┌──────────────────┐
│  Your Building   │                │  Cloud Provider  │
│                  │                │   Data Center    │
│  ┌────────────┐  │                │                  │
│  │  Servers   │  │                │  ┌────────────┐  │
│  │  Storage   │  │                │  │  Compute   │  │
│  │  Network   │  │                │  │  Storage   │  │
│  │  Security  │  │                │  │  Network   │  │
│  └────────────┘  │                │  │  Security  │  │
│                  │                │  └────────────┘  │
│ YOU MANAGE ALL   │                │   PROVIDER       │
│ ✓ Hardware       │                │   MANAGES        │
│ ✓ Software       │                │   ✓ Hardware     │
│ ✓ Maintenance    │                │   ✓ Updates      │
│ ✓ Security       │                │   ✓ Backup       │
│ ✓ Scaling        │                │   ✓ Scaling      │
│ ✓ Compliance     │                │   ✓ Compliance   │
└──────────────────┘                └──────────────────┘
```

Key Characteristics

| Aspect | On-Premises | Cloud |
|--------|-------------|-------|
| **Infrastructure** | You own and maintain | Provider owns |
| **Capital Cost** | High upfront investment | Pay-as-you-go |
| **Scalability** | Limited by hardware | Elastic scaling |
| **Maintenance** | Your responsibility | Provider's responsibility |
| **Deployment Speed** | Weeks/Months | Minutes/Hours |
| **Security Control** | Full control | Shared responsibility |
| **Compliance** | You ensure compliance | Provider provides tools |
| **Flexibility** | Full customization | Predefined services |

***

# Differenece between Region,AD and FD 

 Visual Hierarchy
```
┌─────────────────────────────────────────────────────────────────-┐
│                         OCI Region (us-phoenix-1)                │
│                                                                  │
│  ┌──────────────────────┐  ┌──────────────────────┐              │
│  │   Availability       │  │   Availability       │              │
│  │   Domain 1 (PHX-AD-1)│  │   Domain 2 (PHX-AD-2)│              │
│  │                      │  │                      │              │
│  │  ┌────────────────┐  │  │  ┌────────────────┐  │              │
│  │  │  Fault Domain 1│  │  │  │  Fault Domain 1│  │              │
│  │  │   (Rack 1A)    │  │  │  │   (Rack 2A)    │  │              │
│  │  │  ┌──────────┐  │  │  │  │  ┌──────────┐  │  │              │
│  │  │  │ Server 1 │  │  │  │  │  │ Server 1 │  │  │              │
│  │  │  │ Server 2 │  │  │  │  │  │ Server 2 │  │  │              │
│  │  │  │ Server 3 │  │  │  │  │  │ Server 3 │  │  │              │
│  │  │  └──────────┘  │  │  │  │  └──────────┘  │  │              │
│  │  └────────────────┘  │  │  └────────────────┘  │              │
│  │                      │  │                      │              │
│  │  ┌────────────────┐  │  │  ┌────────────────┐  │              │
│  │  │  Fault Domain 2│  │  │  │  Fault Domain 2│  │              │
│  │  │   (Rack 1B)    │  │  │  │   (Rack 2B)    │  │              │
│  │  │  ┌──────────┐  │  │  │  │  ┌──────────┐  │  │              │
│  │  │  │ Server 4 │  │  │  │  │  │ Server 7 │  │  │              │
│  │  │  │ Server 5 │  │  │  │  │  │ Server 8 │  │  │              │
│  │  │  │ Server 6 │  │  │  │  │  │ Server 9 │  │  │              │
│  │  │  └──────────┘  │  │  │  │  └──────────┘  │  │              │
│  │  └────────────────┘  │  │  └────────────────┘  │              │
│  │                      │  │                      │              │
│  │  ┌────────────────┐  │  │  ┌────────────────┐  │              │
│  │  │  Fault Domain 3│  │  │  │  Fault Domain 3│  │              │
│  │  │   (Rack 1C)    │  │  │  │   (Rack 2C)    │  │              │
│  │  │  ┌──────────┐  │  │  │  │  ┌──────────┐  │  │              │
│  │  │  │Server 10 │  │  │  │  │  │Server 13 │  │  │              │
│  │  │  │Server 11 │  │  │  │  │  │Server 14 │  │  │              │
│  │  │  │Server 12 │  │  │  │  │  │Server 15 │  │  │              │
│  │  │  └──────────┘  │  │  │  │  └──────────┘  │  │              │
│  │  └────────────────┘  │  │  └────────────────┘  │              │
│  └──────────────────────┘  └──────────────────────┘              │
│                                                                  │
└─────────────────────────────────────────────────────────────────-┘
```

 Key Differences

| Feature | Availability Domain (AD) | Fault Domain (FD) |
|---------|--------------------------|-------------------|
| **Scope** | One or more entire data centers within a geographic region | A grouping of hardware (like a rack) within an AD |
| **Failure Protection** | Protects against major data center outages (e.g., fire, flood, major power outages) | Protects against localized hardware failures (e.g., a power supply failure, top-of-rack switch failure) |
| **Maintenance** | Unlikely to have simultaneous planned maintenance across ADs in the same region | Cloud providers stagger updates so only one FD is down at a time within an AD |
| **Quantity** | Usually 1 to 3 per region (depending on the provider and region) | Exactly 3 per Availability Domain in OCI |
| **Network Independence** | Completely isolated network infrastructure, routing, and internet connectivity | Shared network within an AD but isolated power and cooling |
| **Latency** | Higher latency between ADs (typically 1-5ms) | Lower latency within same AD (sub-millisecond) |
| **Cost Impact** | Higher data transfer costs between ADs | Minimal data transfer costs within an AD |



***

Detailed Deep Dive

* Regions

1. What is a Region?

A Region is a **large geographic area** that contains one or more Availability Domains. Each region is a completely independent deployment of OCI services with its own infrastructure, management systems, and API endpoints.

>  Characteristics:
> - **Geographic Independence**: Typically separated by hundreds to thousands of kilometers
> - **Complete Service Isolation**: Each region has its own services, databases, and networks
> - **Independent Operations**: Regions operate independently with their own billing, access controls, and compartments
> - **Regional Endpoints**: Each region has its own API endpoint (e.g., us-phoenix-1.oraclecloud.com)
> - **Data Residency**: Data stays within the region unless explicitly replicated
> - **Regulatory Compliance**: Enables compliance with data sovereignty and residency requirements

> Use Cases:
> - Global applications requiring presence in multiple geographic locations
> - Data residency compliance (GDPR, HIPAA, local regulations)
> - Disaster recovery across continents
> - Reducing latency for end users in different regions
> - Meeting local data sovereignty requirements

> OCI Regions (Examples):
> - **US Regions**: Phoenix (us-phoenix-1), Ashburn (us-ashburn-1), Sao Paulo, Toronto
> - **EMEA Regions**: London (uk-london-1), Frankfurt, Amsterdam, Zurich, Stockholm
> - **APAC Regions**: Tokyo, Seoul, Sydney, Mumbai, Singapore, Melbourne

* Availability Domains (ADs)

1. What is an AD?

An Availability Domain is a **distinct data center location** within an OCI region. Each AD is geographically isolated from other ADs in the same region.

> Characteristics:
> - **Physical Isolation**: Separate physical facilities with independent infrastructure
> - **Independent Infrastructure**: Each AD has its own power supplies, cooling systems, and network connectivity
> - **Geographic Distribution**: Typically spread several kilometers apart to protect against regional disasters
> - **Network Redundancy**: Each AD connects to the internet independently
> - **High Availability**: Deploying resources across multiple ADs ensures your application survives AD-level failures

> Use Cases:
> - Multi-AD deployments for disaster recovery
> - Geo-distributed applications requiring fault tolerance
> - Critical workloads requiring maximum availability

* Fault Domains (FDs)

1. What is an FD?

A Fault Domain is a **logical grouping of hardware** within a single Availability Domain. Think of it as a shared infrastructure unit like a server rack.

> Characteristics:
> - **Hardware Grouping**: Represents servers that share common infrastructure (power, cooling, network switch)
> - **Limited Scope**: Exists only within a single AD
> - **Fixed Count**: OCI provides exactly 3 Fault Domains per AD
> - **Maintenance Windows**: OCI ensures only one FD undergoes maintenance at a time
> - **Planned Outage Protection**: Provides protection against planned and unplanned infrastructure maintenance
2. Why 3 Fault Domains?
- **Resilience**: Can lose one FD and still have 2 operating
- **Maintenance**: Can maintain one FD while others serve traffic
- **Load Distribution**: Can spread 3-way redundancy
- **Majority Consensus**: Useful for database quorums

3. Automatic Spreading:
- OCI automatically distributes instances across FDs
- When you provision 3 or more instances, they're automatically spread across FDs
- This happens without any configuration needed

4. Performance Characteristics:
- **Intra-FD Latency**: <1ms (same physical rack)
- **Inter-FD Latency**: <1ms (within same AD)
- **No Network Penalty**: All within same datacenter

> Use Cases:
> - **Automatic HA**: Just deploy 3 instances, OCI spreads them
> - **Database HA**: Spread DB nodes across FDs for tolerance of rack failures
> - **Web Tier HA**: Spread web servers for tolerance of switch failures
> - **Maintenance Protection**: Guaranteed one FD stays up during updates
> - Spreading compute workloads across FDs for fault tolerance
> - Database deployments with high availability requirements
> - Applications that need automatic failover capability

  Fault Domain Examples:
- FD-1: Rack 1A (Servers 1-3, PSU-A, ToR-A)
- FD-2: Rack 1B (Servers 4-6, PSU-B, ToR-B)
- FD-3: Rack 1C (Servers 7-9, PSU-C, ToR-C)

 Practical Deployment Strategies

 Strategy 1: High Availability within a Single AD
```
Availability Domain 1
├── Fault Domain 1 → Web Server 1
├── Fault Domain 2 → Web Server 2
└── Fault Domain 3 → Web Server 3

Shared Database (replicated across FDs)
```
**Benefit**: Cost-effective, protects against FD-level failures
**Trade-off**: Single point of failure at AD level

 Strategy 2: Disaster Recovery Across ADs
```
Availability Domain 1          Availability Domain 2
├── FD1 → DB Primary           ├── FD1 → DB Standby
├── FD2 → Web Server 1         ├── FD2 → Web Server 1
└── FD3 → Cache Layer          └── FD3 → Cache Layer
```
**Benefit**: Maximum protection against region-wide outages
**Trade-off**: Higher latency, increased data transfer costs

 Summary Table

| Deployment Level | Protection | Availability | Cost |
|-----------------|-----------|--------------|------|
| Single FD | None | ~99.0% | Low |
| Single AD (3 FDs) | Local failures | ~99.9% | Medium |
| Multiple ADs | Major outages | ~99.99% | High |

 Related Concepts

- **Regions**: Geographic areas containing multiple ADs (e.g., us-phoenix-1, uk-london-1)
- **Compartments**: Logical containers for organizing resources within a tenancy
- **Network Isolation**: VCN (Virtual Cloud Network) provides additional network-level isolation
- **Backup & Recovery**: Complements FD/AD strategy for comprehensive disaster recovery

 Best Practices

1. **Always distribute resources across multiple Fault Domains** within an AD for HA
2. **Use multiple Availability Domains** for disaster recovery scenarios
3. **Understand network latency implications** when distributing across ADs
4. **Plan for data transfer costs** between ADs in your budget
5. **Test failover scenarios** regularly to ensure your architecture works as expected
6. **Use OCI's native load balancing** to automatically distribute traffic across FDs/ADs
7. **Monitor resource utilization** to avoid concentration in a single FD

