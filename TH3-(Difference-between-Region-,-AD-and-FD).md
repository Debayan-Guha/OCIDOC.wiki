# What is a Datacenter?
A datacenter is a physical building (or a group of buildings) that houses:
* *Servers* (computers that run applications)
* *Storage* (to keep data)
* *Networking equipment* (routers, switches, firewalls)
* Cooling, power backup, and security systems

*Think of it as a super-secure, highly powered warehouse full of computers that run the cloud services you use.*

# How OCI Uses Datacenters
Oracle Cloud Infrastructure (OCI) has datacenters all over the world. They are grouped into:
```
Datacenter → Availability Domain (AD) → Region
```
* One datacenter = One physical building
* Multiple datacenters close together = One Availability Domain (AD)
* Multiple ADs in one geographic area = One Region (e.g., Phoenix, London, Mumbai)

# Region
It is a localizesd geographic area that contains one or more AD.
## How to choose a Region ?
* **Service Availability :-** Not all services in al region
* **Cost :-** Some regions are cheaper
* **Diasester Recovery :-** Use two different regions

***OCI Regions Worldwide (as of 2025)***
```
AMERICAS
├── US East (Ashburn) - us-ashburn-1
├── US West (Phoenix) - us-phoenix-1
├── Canada Southeast (Toronto) - ca-toronto-1
├── Brazil East (Sao Paulo) - sa-saopaulo-1

EUROPE
├── UK South (London) - uk-london-1
├── Germany Central (Frankfurt) - eu-frankfurt-1
├── Netherlands Northwest (Amsterdam) - eu-amsterdam-1
├── France South (Marseille) - eu-marseille-1

ASIA PACIFIC
├── India West (Mumbai) - ap-mumbai-1
├── Japan East (Tokyo) - ap-tokyo-1
├── South Korea Central (Seoul) - ap-seoul-1
├── Australia East (Sydney) - ap-sydney-1
└── Singapore - ap-singapore-1

MIDDLE EAST & AFRICA
├── UAE East (Dubai) - me-dubai-1
└── South Africa Central (Johannesburg) - me-johannesburg-1
```

# Availability Domain (AD)
An Availability Domain is a physical, isolated datacenter or a group of datacenters within a region. ADs do not share:
* Power
* Cooling
* Internal network
* Physical infrastructure

***Key Characteristics***

| Property | Details |
| :--- | :--- |
| **Isolation** | Complete physical isolation from other ADs |
| **Failure Protection** | A fire/flood in AD1 won't affect AD2 |
| **High Bandwidth** | Connected via low-latency, high-speed encrypted network |
| **Number per Region** | 1 to 3 ADs (Most regions have 3) |
| **Naming** | AD-1, AD-2, AD-3 |

***Visual Representation***
```
                    OCI REGION (e.g., ap-mumbai-1)
┌────────────────────────────────────────────────────────┐
│                                                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │   AD-1      │  │   AD-2      │  │   AD-3      │   │
│  │             │  │             │  │             │   │
│  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │   │
│  │ │Datacenter│ │  │ │Datacenter│ │  │ │Datacenter│ │   │
│  │ │  (1-3)  │ │  │ │  (1-3)  │ │  │ │  (1-3)  │ │   │
│  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │   │
│  │             │  │             │  │             │   │
│  │ Power 🔋    │  │ Power 🔋    │  │ Power 🔋    │   │
│  │ Cooling ❄️  │  │ Cooling ❄️  │  │ Cooling ❄️  │   │
│  │ Network 🌐  │  │ Network 🌐  │  │ Network 🌐  │   │
│  └─────────────┘  └─────────────┘  └─────────────┘   │
│                                                        │
│         < 1ms latency between any ADs >               │
└────────────────────────────────────────────────────────┘
```

# Fault Domain (FD)
A **Fault Domain** is a logical grouping of hardware within a single Availability Domain (AD). It acts as an anti-affinity layer, ensuring that your resources are placed on different physical hardware (racks) to protect against localized hardware failures.

***Key Characteristics***
| Property | Details |
| :--- | :--- |
| **What it protects against** | Server crashes, power supply failures, rack switch failures |
| **Number per AD** | Exactly **3 Fault Domains** per AD (FD1, FD2, FD3) |
| **Physical separation** | Resources use different racks, power supplies, and network switches |
| **Shared Infrastructure** | Resources share the same building, cooling, and AD-level network |
| **Automatic Placement** | OCI can spread resources across FDs automatically to ensure high availability |

***Visual Representation***
```
                    AVAILABILITY DOMAIN (AD-1)
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│  │   FAULT DOMAIN 1  │ │   FAULT DOMAIN 2  │ │   FAULT DOMAIN 3  │
│  │                   │ │                   │ │                   │
│  │ Rack A            │ │ Rack B            │ │ Rack C            │
│  │ Power Supply A1   │ │ Power Supply B1   │ │ Power Supply C1   │
│  │ Switch A1         │ │ Switch B1         │ │ Switch C1         │
│  │                   │ │                   │ │                   │
│  │ ┌─────┐ ┌─────┐   │ │ ┌─────┐ ┌─────┐   │ │ ┌─────┐ ┌─────┐   │
│  │ │Server│ │Server│   │ │ │Server│ │Server│   │ │ │Server│ │Server│   │
│  │ │  1  │ │  2  │   │ │ │  3  │ │  4  │   │ │ │  5  │ │  6  │   │
│  │ └─────┘ └─────┘   │ │ └─────┘ └─────┘   │ │ └─────┘ └─────┘   │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘   │
│                                                             │
│         < 0.1 ms latency within same AD >                  │
└─────────────────────────────────────────────────────────────┘
```
***Why Fault Domains Matter***
| Failure Type | Fault Domain Protection |
| :--- | :--- |
| **Rack power supply fails** | Only resources in that specific FD (e.g., FD1) are affected |
| **Network switch fails** | Only resources in that specific FD (e.g., FD2) are affected |
| **Server hardware failure** | Only that single server is affected; others in different FDs remain safe |
| **Cooling failure in one rack** | Only resources in that specific FD (e.g., FD3) are affected |

***Without vs With Fault Domains***
```
❌ WITHOUT Fault Domain awareness
         Web Server 1 ─── Rack A (FD1)
         Web Server 2 ─── Rack A (FD1)
         Web Server 3 ─── Rack A (FD1)
         
If Rack A power fails → ALL 3 servers down

✅ WITH Fault Domain awareness
         Web Server 1 ─── Rack A (FD1)
         Web Server 2 ─── Rack B (FD2)
         Web Server 3 ─── Rack C (FD3)
         
If Rack A power fails → Only Server 1 down (Servers 2 & 3 work)
```
***Why 3 Fault Domains***
* **Resilience :-** Can loose 1 FD and still have 2 operating
* **Maintainance :-** Can maintain 1 FD while other serve traffic
* **Load Distribution :-** Can spread 3 way redundancy

# Comparison (Region , AD , FD)
| Feature | Region | Availability Domain (AD) | Fault Domain (FD) |
| :--- | :--- | :--- | :--- |
| **Physical separation** | Thousands of miles | Miles apart | Same building, different racks |
| **Protects against** | Natural disasters (earthquake, flood) | Building-level failure (fire, power outage) | Rack-level failure (switch, PSU) |
| **Latency between** | 50-200 ms | < 1 ms | < 0.1 ms |
| **Number** | ~40+ globally | 1-3 per region | 3 per AD |
| **Cost impact** | Cross-region data transfer costs | No additional cost | No additional cost |
| **Used for** | Disaster recovery, data sovereignty | High availability within region | High availability within AD |
