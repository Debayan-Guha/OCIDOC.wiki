# Understanding Disaster Recovery & High Availability Architectures on OCI

When designing a cloud infrastructure on **Oracle Cloud Infrastructure (OCI)**, choosing the right availability and disaster recovery (DR) strategy is crucial. Whether you are running databases, application servers, or object storage, you need to decide how your primary site and secondary/backup sites interact.



## 1. Hot-Hot Architecture (Active-Active)

### What is it?

In a **Hot-Hot** setup, two or more data centers (or OCI regions/availability domains) are running simultaneously and actively handling live traffic at the same time.

Imagine two identical supermarkets open on opposite sides of town. Customers can go to either one, and both have fully stocked shelves and cashiers ready.

### Architecture Diagram

```text
[ Users / Internet Traffic ]
           |
           v
 [ OCI Traffic Management / DNS ]
      /                    \
     / (Reroutes instantly) \
    v                        v
+------------------------+  +------------------------+
| OCI Region A (Ashburn) |  | OCI Region B (Phoenix) |
|                        |  |                        |
|  - Active Load Balancer|  |  - Active Load Balancer|
|  - Compute App Servers |  |  - Compute App Servers |
|  - Primary DB (Active) |  |  - Primary DB (Active) |
+------------------------+  +------------------------+
            \                      /
             \--- (Bi-Directional)-/
               (Real-Time Sync)
```

### How it works on OCI:

* **Traffic Distribution:** OCI Traffic Management or a Global Load Balancer routes incoming user requests to the closest or healthiest OCI region (e.g., Ashburn and Phoenix).

* **Data Synchronization:** Databases use active-active replication (such as Oracle GoldenGate or Autonomous Database cross-region replication) so that data written in one region is instantly available in the other.

* **Failover:** If one region goes completely offline, the load balancer automatically reroutes 100% of the traffic to the surviving region instantly.

### Pros & Cons

* **Pros:** Zero downtime (RTO = 0), virtually zero data loss (RPO $\approx$ 0), and great performance because traffic is spread out.

* **Cons:** Most expensive option because you pay for double the full-capacity infrastructure running 24/7. It also requires complex application design to handle simultaneous writes.

---

## 2. Hot-Warm Architecture (Active-Passive with Warm Standby)

### What is it?

In a **Hot-Warm** setup, your primary site handles all live production traffic. Your secondary site is also running, but it is kept at a reduced capacity or in a standby state—just warm enough to stay synchronized with the primary site, but not ready to handle a full production load without scaling up first.

Imagine having a backup delivery truck idling with the engine warm. It has some fuel and is ready to go, but it needs cargo loaded and a full crew before it can hit the highway.

### Architecture Diagram

```text
[ Users / Internet Traffic ]
           |
           v
 [ OCI Traffic Management / DNS ]
           |
           +-----------------------------+
           | (Normal Flow)               | (Manual / Auto Failover)
           v                             v
+------------------------+    +------------------------+
| OCI Region A (Primary) |    | OCI Region B (Standby) |
|                        |    |                        |
|  - Full Load Balancer  |    |  - Scaled-Down LB      |
|  - Full Compute Fleet  |    |  - Minimal Compute     |
|  - Primary DB (Active) |    |  - Standby DB (Sync)   |
+------------------------+    +------------------------+
           \                             /
            \--- (Continuous Streaming)-/
```

### How it works on OCI:

* **Primary Site (Hot):** Runs full production compute instances, databases, and load balancers.

* **Secondary Site (Warm):** Runs scaled-down compute instances (or minimal resource configurations) with a standby database continuously receiving replication streams from the primary database.

* **Failover:** If the primary region fails, administrators (or automated OCI events/functions) scale up the compute resources in the warm region, switch the database role to primary, and point the DNS/Load Balancer to the new region.

### Pros & Cons

* **Pros:** More cost-effective than Hot-Hot because you don't pay for full production compute resources on the standby side. Reasonable recovery times.

* **Cons:** Takes some time (Recovery Time Objective, or RTO, is minutes to an hour) to scale up resources and shift traffic during a disaster.

---

## 3. Hot-Cold Architecture (Active-Passive with Backup/Cold Standby)

### What is it?

In a **Hot-Cold** setup, your primary site does all the work. Your secondary site is completely turned off or exists only as stored data backups. No compute servers are running in the secondary location until disaster strikes.

Imagine keeping your winter clothes packed away in storage boxes in the attic. They exist, but you aren't wearing them or using them until a blizzard hits.

### Architecture Diagram

```text
[ Users / Internet Traffic ]
           |
           v
+------------------------+
| OCI Region A (Primary) |
|                        |
|  - Active Production   |
|  - Local Databases     |
+------------------------+
           |
           | (Periodic Backups / Snapshots)
           v
+------------------------+
| OCI Object Storage     | <--- (Stored Safely Offsite)
+------------------------+
           |
           | (Manual Provisioning & Restore Only During Disaster)
           v
+------------------------+
| OCI Region B (Cold)    |
|                        |
|  - NO Compute Running  |
|  - Spin up via scripts |
|    when disaster hits  |
+------------------------+
```

### How it works on OCI:

* **Primary Site (Hot):** Fully operational production environment.

* **Secondary Site (Cold):** Data backups (snapshots, database backups, configuration files) are stored securely in **OCI Object Storage** or replicated via block volume backups. No compute instances are provisioned.

* **Failover:** If the primary region goes down, you must manually (or via Terraform/Resource Manager scripts) provision new compute instances, attach the storage volumes, restore the database from OCI Object Storage, and redirect traffic.

### Pros & Cons

* **Pros:** Lowest cost option for disaster recovery. You only pay for storage until you actually need to spin up servers during an emergency.

* **Cons:** Longest recovery time (RTO can be hours) because everything has to be built and restored from scratch during an outage.

---

## Summary Comparison Table

| Feature | Hot-Hot (Active-Active) | Hot-Warm (Active-Passive) | Hot-Cold (Active-Passive) | 
| ----- | ----- | ----- | ----- | 
| **Primary Site Status** | Active (Handling traffic) | Active (Handling traffic) | Active (Handling traffic) | 
| **Secondary Site Status** | Active (Handling traffic too) | Running at minimal capacity | Inactive / Data backups only | 
| **RTO (Recovery Time)** | Near Zero (Instant) | Minutes (Fast) | Hours (Slower setup required) | 
| **RPO (Data Loss)** | Zero / Near Zero | Very Low | Low to Moderate (depends on backup frequency) | 
| **Cost** | Highest (\$$$$) | Moderate (\$\$) | Lowest (\$) | 
| **Best Used For** | Mission-critical financial apps, global web apps | Standard enterprise apps needing quick failover | Non-critical systems, compliance archives | 