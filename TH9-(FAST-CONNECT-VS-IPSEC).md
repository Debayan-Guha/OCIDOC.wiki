# OCI Connectivity: FastConnect vs. IPsec VPN Notes


## 📌 Executive Summary
In Oracle Cloud Infrastructure (OCI), connecting an on-premises data center or corporate network to an OCI Virtual Cloud Network (VCN) is a fundamental architectural requirement. Oracle provides two primary hybrid cloud connectivity options: **OCI FastConnect** and **OCI IPsec VPN**. Selecting the right solution depends on required bandwidth, latency tolerance, budget, setup timeframe, and security compliance.


## 🎯 Core Concepts

### 1. OCI FastConnect
* **Definition:** A dedicated, private, high-speed network connection that bypasses the public internet completely to link an on-premises network directly to OCI.
* **Key Characteristic:** Delivers predictable, consistent network performance with near-zero jitter and low latency.
* **Primary Mechanics:** Uses a dedicated physical port (1 Gbps, 10 Gbps, 100 Gbps) or partner network (Equinix, Megaport, AT&T, etc.) routed to an OCI **Dynamic Routing Gateway (DRG)**.

### 2. OCI IPsec VPN (Site-to-Site VPN)
* **Definition:** An encrypted network tunnel established over the public internet between an on-premises Customer Premise Equipment (CPE) router and an OCI Dynamic Routing Gateway (DRG).
* **Key Characteristic:** Fast, easy, and cost-effective to deploy, but subject to public internet traffic fluctuations, latency jitter, and bandwidth limits.
* **Primary Mechanics:** Utilizes standard IPsec encryption (IKEv1/IKEv2) with static or dynamic (BGP) routing over standard internet connections.


## 📊 Summary Comparison Matrix

| Feature | OCI FastConnect | OCI IPsec VPN |
| :--- | :--- | :--- |
| **Network Path** | Private dedicated connection (Bypasses Internet) | Public Internet (Encrypted Tunnel) |
| **Bandwidth Options** | 1 Gbps, 10 Gbps, 100 Gbps (Scalable port speeds) | Up to ~1 Gbps per tunnel (Aggregated up to ~2-3 Gbps max) |
| **Latency & Jitter** | Extremely low, fixed, and predictable | Variable (Subject to internet routing and ISP congestion) |
| **SLA & Reliability** | Guaranteed 99.9% / 99.95% uptime SLA | Best-effort (No SLA over the public internet portion) |
| **Security** | Private traffic isolation (Encryption optional via MACsec/IPsec) | Mandatory IPsec encryption (AES-256) |
| **Setup Time** | Days to weeks (Requires telecom provisioning / circuit delivery) | Minutes to hours (Software/Router config only) |
| **Cost Model** | Port charges (OCI) + Partner/Provider connectivity circuit costs | Inbound free; low/standard OCI egress data transfer rates |
| **Primary OCI Edge Component** | Dynamic Routing Gateway (DRG) + FastConnect Cross-Connect | Dynamic Routing Gateway (DRG) + IPSec Connection |


## 🏗️ Architectural Deployment Models

```text
1. FastConnect (Private Dedicated Highway)
   [ On-Premises Data Center ] ════════════════════════════════ [ OCI DRG ] ──► [ VCN ]
                                 (Private Circuit / No Internet)

2. IPsec VPN (Encrypted Internet Tunnel)
   [ On-Premises CPE ] ──────🔒 (Encrypted IPsec Tunnel over Internet) 🔒──────► [ OCI DRG ] ──► [ VCN ]