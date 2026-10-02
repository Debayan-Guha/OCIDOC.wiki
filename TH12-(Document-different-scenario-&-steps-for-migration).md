# OCI Lab: Document Different Migration Scenarios & Steps

## Objective

# Understand how to identify, plan, and document different migration scenarios involving Oracle Cloud Infrastructure (OCI).

The focus is on:

- Migration scenarios
- Migration strategies
- Dependency assessment
- Connectivity
- Migration steps
- Data validation
- Cutover
- Rollback
- Post-migration activities

---

# 1. What is Cloud Migration?

Cloud migration is the process of moving applications, servers, databases, storage, and related workloads from one environment to another.

Common examples:

    On-Premises -> OCI
    AWS -> OCI
    VMware -> OCI
    OCI Region -> OCI Region
    OCI Tenancy -> OCI Tenancy
    OCI -> Azure
    Existing OCI Architecture -> New OCI Architecture

Migration is not simply copying a server. The application dependencies, network, security, data, DNS, monitoring, and backup requirements must also be considered.

---

# 2. Migration Scenarios at a Glance

| # | Scenario | Example | Business Driver | Typical Connectivity |
|---|---|---|---|---|
| 1 | Region to Region | OCI Ashburn -> OCI Phoenix | Reduce latency, DR, regional requirements | Remote Peering / appropriate OCI connectivity |
| 2 | Tenancy to Tenancy | OCI Tenancy A -> OCI Tenancy B | Company split, ownership change | Private connectivity where required |
| 3 | Cloud to Cloud | OCI -> Azure | Multi-cloud, company standardization | FastConnect / ExpressRoute or VPN |
| 4 | On-Premises to Cloud | Data Center -> OCI | Hardware refresh, modernization, scalability | FastConnect or Site-to-Site VPN |
| 5 | VMware to OCI | VMware -> OCI Compute | Data center migration | FastConnect or VPN |
| 6 | AWS to OCI | AWS EC2 -> OCI Compute | Cloud migration / consolidation | VPN or private connectivity |
| 7 | Database Migration | On-Premises DB -> OCI Database | Database modernization | FastConnect or VPN |
| 8 | OCI Architecture Migration | Existing OCI architecture -> New OCI architecture | Modernization, security, scalability | OCI networking |

---

# 3. Migration Approach

A migration generally follows these phases:

| Phase | What We Do |
|---|---|
| 1. Discover & Assess | Identify servers, applications, databases, dependencies, users, and current architecture |
| 2. Select Strategy | Decide whether to rehost, replatform, refactor, repurchase, retain, or retire |
| 3. Design | Design target architecture, network, security, backup, and recovery |
| 4. Build | Prepare the target OCI environment |
| 5. Connect | Establish connectivity between source and target |
| 6. Migrate & Test | Move workloads/data and validate the target |
| 7. Cutover | Switch users or application traffic to the target |
| 8. Hypercare | Closely monitor the new environment |
| 9. Decommission | Remove the source environment after acceptance |

---

# 4️⃣ Migration Strategy — The 6 R's

> **Big Idea:** Not every application should be migrated the same way.
> Some are moved as-is, some are improved, some are rebuilt, some are replaced, some stay, and some are removed.
>
> The **6 R's** are the six standard strategies used to decide *how* each application will be migrated.

---

## 🧭 The 6 R's at a Glance

| # | Strategy | One-Line Meaning | Effort | Benefit |
|---|---|---|---|---|
| 1 | **Rehost** | Move as-is (lift & shift) | 🟢 Low | 🟡 Fast, basic |
| 2 | **Replatform** | Move with small improvements | 🟡 Medium | 🟢 Better managed |
| 3 | **Refactor** | Redesign for cloud-native | 🔴 High | 🟢🟢 Maximum benefit |
| 4 | **Repurchase** | Replace with SaaS | 🟡 Medium | 🟢 Modern, no maintenance |
| 5 | **Retain** | Keep where it is | 🟢 Low | 🟡 No change now |
| 6 | **Retire** | Turn it off | 🟢 Low | 🟢 Cost saving |

> 💡 **How to choose:** Ask — *Does it need to change? How fast? How much budget? What's the business value?*

---

## 1️⃣ Rehost — "Lift and Shift"

> Move the workload with **minimal changes**.

### What It Means

| Aspect | Detail |
|---|---|
| Action | Copy the existing server / VM to OCI **without modifying** the application |
| Also Known As | Lift and shift |
| Change Level | 🟢 Very low — almost none |
| Speed | 🚀 Fastest migration option |

### Visual

| Step | → | Next |
|---|---|---|
| Existing VM | → | OCI Compute |

### When to Use

| Use When | Avoid When |
|---|---|
| Application must move **quickly** | You want cloud-native benefits |
| No time or budget for redesign | Long-term cost optimization is the goal |
| Application works fine as-is | Application has scaling issues |

### Pros & Cons

| ✅ Pros | ❌ Cons |
|---|---|
| Fastest migration | Doesn't use cloud-native features |
| Lowest risk | May carry old inefficiencies |
| Simple to plan and execute | Higher long-term cost possible |

---

## 2️⃣ Replatform — "Lift, Tinker, and Shift"

> Move the application while making **limited improvements**.

### What It Means

| Aspect | Detail |
|---|---|
| Action | Move the app but change **some infrastructure** |
| Change Level | 🟡 Small — targeted improvements |
| Application | Mostly retained |
| Infrastructure | Partially changed (e.g., managed services) |

### Visual Example

| Step | → | Next |
|---|---|---|
| Self-managed Database | → | OCI Managed Database |

### Real-World Examples

| From | To |
|---|---|
| Self-managed MySQL | OCI MySQL HeatWave |
| Self-managed Oracle DB | OCI Autonomous Database |
| Manual backups | OCI automated backups |
| Self-managed OS patching | Managed patching |

### When to Use

| Use When | Avoid When |
|---|---|
| You want **managed service** benefits | App cannot tolerate any change |
| You want to reduce operational effort | No equivalent managed service exists |
| You want moderate improvement | Full redesign is planned later |

### Pros & Cons

| ✅ Pros | ❌ Cons |
|---|---|
| Lower ops overhead | Requires some testing/change |
| Better performance/reliability | Slightly longer than rehost |
| Uses cloud managed services | Some reconfiguration needed |

---

## 3️⃣ Refactor — "Redesign for Cloud"

> Redesign the application to **take better advantage of cloud capabilities**.

### What It Means

| Aspect | Detail |
|---|---|
| Action | Re-architect the application for cloud-native design |
| Change Level | 🔴 High — major redesign |
| Effort | Highest of all 6 R's |
| Benefit | Maximum scalability, resilience, and cost efficiency |

### Visual Example

| Step | → | Next |
|---|---|---|
| Monolithic Application | → | Load Balancer |
| Load Balancer | → | Application Tier |
| Application Tier | → | Managed Database |

### What Changes

| Old Design | New Cloud-Native Design |
|---|---|
| Single monolith | Microservices / tiers |
| Fixed capacity | Auto-scaling |
| Single point of failure | Multi-AZ / HA |
| Manual scaling | Elastic scaling |
| Self-managed DB | Managed DB |
| No load balancer | Load Balancer + Health Checks |

### When to Use

| Use When | Avoid When |
|---|---|
| Business wants **modernization** | Time/budget is limited |
| Application must scale elastically | App is being retired soon |
| Resilience is a priority | Business can't accept redesign risk |
| Long-term ROI justifies effort | Simple move is enough |

### Pros & Cons

| ✅ Pros | ❌ Cons |
|---|---|
| Maximum cloud benefit | Highest cost & effort |
| Best scalability & HA | Longest timeline |
| Better cost optimization long-term | Requires skilled team |
| Cloud-native security | Higher migration risk |

---

## 4️⃣ Repurchase — "Replace with SaaS"

> Replace the existing application with a **SaaS product**.

### What It Means

| Aspect | Detail |
|---|---|
| Action | Drop the current app and adopt a SaaS equivalent |
| Change Level | 🟡 Medium — new product, new processes |
| Ownership | Vendor manages the product |
| Migration | Data migration + user retraining |

### Examples

| Old Application | SaaS Replacement |
|---|---|
| Self-hosted CRM | Salesforce |
| On-prem Email Server | Microsoft 365 |
| Custom HR Tool | Workday / BambooHR |
| Self-hosted ITSM | ServiceNow |

### When to Use

| Use When | Avoid When |
|---|---|
| A mature SaaS product exists | No SaaS equivalent fits |
| Business wants to drop maintenance | Data residency/compliance blocks it |
| Faster time-to-value is needed | Custom features are critical |
| Cost model favors subscription | Long-term cost is higher than keeping |

### Pros & Cons

| ✅ Pros | ❌ Cons |
|---|---|
| No infrastructure to maintain | Vendor lock-in risk |
| Continuous vendor updates | Recurring subscription cost |
| Faster feature delivery | Data migration complexity |
| Built-in security & compliance | Less customization |

---

## 5️⃣ Retain — "Keep It Where It Is"

> Keep the application in the **existing environment** because migration is not currently required or practical.

### What It Means

| Aspect | Detail |
|---|---|
| Action | Do **not** migrate now |
| Change Level | 🟢 None |
| Reason | Not worth migrating yet, or not possible now |
| Revisit | Yes — later review may change decision |

### When to Use

| Use When | Reason |
|---|---|
| App is being retired soon | Not worth migration cost |
| No cloud equivalent exists | Technically not feasible |
| Compliance blocks migration | Regulatory restriction |
| Dependency still on-prem | Migration would break it |
| Low business value | ROI not justified yet |

### Pros & Cons

| ✅ Pros | ❌ Cons |
|---|---|
| No migration cost now | Still maintaining on-prem |
| No disruption | May miss cloud benefits |
| Safe for edge cases | Needs periodic re-evaluation |

> 💡 **Note:** Retain is not "ignore" — it's a **deliberate decision** that can be revisited.

---

## 6️⃣ Retire — "Turn It Off"

> Remove an application that is **no longer required**.

### What It Means

| Aspect | Detail |
|---|---|
| Action | Decommission the application entirely |
| Change Level | 🟢 None — it goes away |
| Benefit | Immediate cost & complexity reduction |
| Risk | Must confirm nothing depends on it |

### When to Use

| Use When | Reason |
|---|---|
| Application is unused | No business value |
| Duplicate functionality exists | Redundant tool |
| Superseded by another app | Newer system replaced it |
| Costs more than value | Poor ROI |

### Retire Checklist

| ✔ | Item |
|---|---|
| ☐ | Confirmed no active users |
| ☐ | Confirmed no dependencies |
| ☐ | Data archived if needed |
| ☐ | Compliance sign-off |
| ☐ | Backup taken (if required) |
| ☐ | DNS / firewall entries removed |
| ☐ | Licenses cancelled |
| ☐ | Documentation updated |

### Pros & Cons

| ✅ Pros | ❌ Cons |
|---|---|
| Saves cost immediately | Risk if something still uses it |
| Reduces complexity | Requires careful verification |
| Improves security posture | Data retention obligations |
| Frees up resources | Irreversible after data deletion |

---

# 5. Discovery and Dependency Mapping

Before migration, document the existing environment.

## Information to Collect

- Servers
- CPU and memory
- Operating systems
- Storage
- Databases
- Applications
- IP addresses
- DNS
- Load balancers
- Network configuration
- Security rules
- IAM
- SSL certificates
- Scheduled jobs
- Third-party integrations
- Backup
- Monitoring
- Performance baseline

## Dependency Mapping

Identify:

    Application
        |
        +-- Database
        +-- File Storage
        +-- Other Applications
        +-- DNS
        +-- Authentication
        +-- External APIs
        +-- Load Balancer

Applications with strong dependencies should normally be planned in the same migration wave or in a carefully coordinated sequence.

---

# 6️⃣ Migration Waves

> **Big Idea:** Large environments should normally be migrated in **waves** rather than moving everything at once.
> A wave is a **group of workloads** that are migrated together in a planned, coordinated phase.

---

## 🌊 What Is a Migration Wave?

| Aspect | Detail |
|---|---|
| Definition | A planned group of workloads migrated together in one phase |
| Purpose | Reduce risk, manage complexity, and control dependencies |
| Approach | Move in **phased batches** instead of one big move |
| Order | Start with **low-risk**, end with **business-critical** |

### Why Use Waves?

| Reason | Benefit |
|---|---|
| Risk reduction | Problems affect only one wave, not everything |
| Easier testing | Each wave is validated before the next |
| Better resource planning | Teams are not overloaded |
| Rollback is safer | Only the current wave needs to be rolled back |
| Business continuity | Critical systems are moved last, with confidence |
| Lessons learned | Each wave improves the next |

---

## 📋 Example Wave Plan

| Wave | Target Workload | Risk Level | Business Impact |
|---|---|---|---|
| **Wave 1** | Low-risk application | 🟢 Low | Minimal |
| **Wave 2** | Development workloads | 🟢 Low | None (non-prod) |
| **Wave 3** | QA workloads | 🟡 Medium | None (non-prod) |
| **Wave 4** | Medium-criticality production | 🟠 Medium-High | Moderate |
| **Wave 5** | Business-critical production | 🔴 High | High |

> 💡 **Rule of thumb:** Never start with the most critical system.
> Start small, learn, then scale up.

---

## 🔍 Understanding Each Wave

### 🟢 Wave 1 — Low-Risk Application

| Aspect | Detail |
|---|---|
| What | Simplest, least critical app |
| Why First | Validate tools, connectivity, and process |
| Risk | 🟢 Very low |
| Purpose | Prove the migration approach works |

**Goal:** Learn the process with minimal business impact.

---

### 🟢 Wave 2 — Development Workloads

| Aspect | Detail |
|---|---|
| What | Dev environments |
| Why Early | No production impact |
| Risk | 🟢 Low |
| Purpose | Test tooling with real workloads |

**Goal:** Confirm migration works on real (but non-production) systems.

---

### 🟡 Wave 3 — QA Workloads

| Aspect | Detail |
|---|---|
| What | QA / Test environments |
| Why Here | Slightly closer to production |
| Risk | 🟡 Medium |
| Purpose | Validate testing capabilities post-migration |

**Goal:** Make sure testing environments still function after migration.

---

### 🟠 Wave 4 — Medium-Criticality Production

| Aspect | Detail |
|---|---|
| What | Production apps that are important but not business-stopping |
| Why Here | Real production, but manageable impact |
| Risk | 🟠 Medium-High |
| Purpose | Prove production cutover process |

**Goal:** Validate the cutover process with real users and real impact.

---

### 🔴 Wave 5 — Business-Critical Production

| Aspect | Detail |
|---|---|
| What | The most critical business systems |
| Why Last | Zero tolerance for failure |
| Risk | 🔴 High |
| Purpose | Migrate with maximum confidence and preparation |

**Goal:** Move critical systems only after the process is fully proven.

---

## 🧱 What Each Wave Must Have

> Every wave must be **fully documented and approved** before execution.

| # | Component | What It Covers |
|---|---|---|
| 1 | **Scope** | Which applications, servers, databases, and data are in this wave |
| 2 | **Dependencies** | What this wave depends on (other waves, systems, teams) |
| 3 | **Migration Strategy** | Which R (Rehost, Replatform, Refactor, etc.) applies to each item |
| 4 | **Testing Plan** | How the migrated workloads will be validated |
| 5 | **Cutover Plan** | Exact steps to switch traffic and users |
| 6 | **Rollback Plan** | Steps to revert if something goes wrong |
| 7 | **Business Approval** | Formal sign-off from the business owner |

---

## 📊 Wave Component Details

### 1️⃣ Scope

| Aspect | Detail |
|---|---|
| What | List of all items in the wave |
| Includes | Applications, servers, DBs, data, integrations |
| Purpose | Clearly define what is and isn't in the wave |
| Owner | Technical lead |

### 2️⃣ Dependencies

| Aspect | Detail |
|---|---|
| What | Everything this wave relies on |
| Includes | Other waves, shared services, DNS, IAM, external systems |
| Purpose | Ensure sequencing is correct |
| Owner | Architect / technical lead |

### 3️⃣ Migration Strategy

| Aspect | Detail |
|---|---|
| What | Which of the 6 R's applies to each item |
| Includes | Rehost / Replatform / Refactor / Repurchase / Retain / Retire |
| Purpose | Define how each workload moves |
| Owner | Migration lead |

### 4️⃣ Testing Plan

| Aspect | Detail |
|---|---|
| What | How the wave will be tested |
| Includes | Dev / QA / UAT stages, functional tests, performance tests |
| Purpose | Confirm the wave works before cutover |
| Owner | QA / test lead |

### 5️⃣ Cutover Plan

| Aspect | Detail |
|---|---|
| What | Step-by-step switchover process |
| Includes | Notify users, freeze changes, stop writes, final sync, DNS switch, smoke tests |
| Purpose | Ensure a controlled, low-risk switch |
| Owner | Cutover manager |

### 6️⃣ Rollback Plan

| Aspect | Detail |
|---|---|
| What | Procedure to revert to source |
| Includes | Triggers, steps, ownership, decision authority |
| Purpose | Protect business if cutover fails |
| Owner | Migration lead + business owner |

### 7️⃣ Business Approval

| Aspect | Detail |
|---|---|
| What | Formal sign-off to proceed |
| Includes | Go/No-Go decision, stakeholder alignment |
| Purpose | Ensure business is ready and aware |
| Owner | Business owner |

---

## 🔄 Wave Execution Flow

| Step | → | Next |
|---|---|---|
| Plan the wave | → | Approve the wave |
| Approve the wave | → | Prepare target |
| Prepare target | → | Migrate workloads |
| Migrate workloads | → | Test the wave |
| Test the wave | → | Cutover |
| Cutover | → | Validate |
| Validate | → | Close the wave |
| Close the wave | → | Start next wave |

---

## ⚠️ Common Mistakes to Avoid

| ❌ Mistake | ✅ Correct Approach |
|---|---|
| Migrating everything at once | Break into waves |
| Starting with critical production | Start with low-risk workloads |
| Skipping testing after each wave | Fully test each wave before the next |
| Ignoring dependencies | Map dependencies carefully before sequencing |
| No rollback plan | Define rollback for every wave |
| No business approval | Get formal sign-off before cutover |
| No lessons-learned review | Review each wave before starting the next |

---

# 7. Scenario 1 - OCI Region to Region

## Example

    OCI Ashburn
         |
         v
    OCI Phoenix

## Possible Reasons

- Reduce latency
- Disaster recovery
- Regional requirements
- Data residency
- Capacity requirements

## Steps

1. Assess the source environment.
2. Confirm required OCI services and capacity in the target region.
3. Design the target VCN, subnets, routing, security, compute, storage, and database.
4. Configure required connectivity between the regions.
5. Migrate or replicate application data.
6. Deploy and test the application in the target region.
7. Perform final synchronization.
8. Switch application traffic to the target region.
9. Validate the application.
10. Keep the original region available until acceptance is complete.

---

# 8. Scenario 2 - OCI Tenancy to Tenancy

## Example

    OCI Tenancy A
          |
          v
    OCI Tenancy B

## Possible Reasons

- Company split
- Change of ownership
- Merger or acquisition
- Organizational separation
- Separate administration or billing

## Important Point

Moving a resource between compartments within the same tenancy is different from migrating a workload between two tenancies.

A tenancy-to-tenancy migration normally requires preparation of the target tenancy and recreation or migration of the required infrastructure, IAM configuration, networking, and workloads.

## Steps

1. Identify the source and target tenancies.
2. Identify applications, data, dependencies, and owners.
3. Obtain required approvals.
4. Prepare the target tenancy.
5. Create required compartments and IAM policies.
6. Build the target network.
7. Configure required connectivity.
8. Migrate compute, storage, databases, and applications.
9. Validate security and access.
10. Test the application.
11. Perform cutover.
12. Remove temporary access after successful acceptance.

---

# 9. Scenario 3 - OCI to Azure

## Example

    OCI
     |
     | Private Connectivity
     |
    Azure

## Possible Reasons

- Multi-cloud requirements
- Company standardization
- Microsoft ecosystem integration
- Azure-specific services
- Business restructuring

## Connectivity Options

| Option | Use |
|---|---|
| OCI FastConnect + Azure ExpressRoute | Private connectivity for production workloads |
| Partner connectivity | Where direct connectivity is not available |
| Site-to-Site VPN | Smaller workloads or backup connectivity |

## Service Mapping

| OCI | Azure |
|---|---|
| Compute | Azure Virtual Machines |
| VCN | Azure VNet |
| Load Balancer | Azure Load Balancer / Application Gateway |
| Object Storage | Azure Blob Storage |
| IAM | Microsoft Entra ID + Azure RBAC |
| OCI Vault | Azure Key Vault |
| Monitoring | Azure Monitor |

## Steps

1. Inventory OCI workloads and dependencies.
2. Map OCI services to the target Azure architecture.
3. Estimate cost and required capacity.
4. Design the Azure landing zone.
5. Build the Azure network and security architecture.
6. Establish OCI-to-Azure connectivity.
7. Test routing, DNS, ports, latency, and bandwidth.
8. Migrate applications and data.
9. Test in Dev, QA, and UAT.
10. Perform final synchronization.
11. Switch application traffic to Azure.
12. Monitor during hypercare.
13. Keep OCI available until final acceptance.

---

# 10. Scenario 4 - On-Premises to OCI

## Example

    On-Premises Data Center
              |
              | FastConnect / VPN
              |
              v
             OCI

## Possible Reasons

- Hardware reaching end of life
- Data center modernization
- Application modernization
- Scalability
- Disaster recovery
- Need for additional compute capacity

## Steps

1. Inventory physical and virtual servers.
2. Document applications and dependencies.
3. Decide the migration strategy for each application.
4. Design the OCI landing zone.
5. Create compartments, IAM, VCN, subnets, routing, and security.
6. Prepare Compute, Database, Storage, Load Balancer, and monitoring.
7. Establish FastConnect or Site-to-Site VPN.
8. Test connectivity.
9. Migrate a low-risk workload first.
10. Validate the migrated workload.
11. Migrate remaining workloads in planned waves.
12. Perform production cutover.
13. Keep the source environment available until acceptance.

---

# 11. Scenario 5 - VMware to OCI

OCI Cloud Migrations can be used for migrating supported VMware virtual machines to OCI Compute.

## Example

    VMware Environment
            |
            | Migration
            v
    OCI Compute

## Steps

1. Inventory VMware virtual machines.
2. Identify CPU, memory, storage, OS, and network requirements.
3. Prepare the OCI environment.
4. Configure required migration prerequisites.
5. Discover the VMware workloads.
6. Assess the workloads and select the migration wave.
7. Configure replication/migration.
8. Validate the migrated workload.
9. Test the application.
10. Perform final synchronization.
11. Cut over to OCI Compute.
12. Validate the application.
13. Retain the source until acceptance.

---

# 12. Scenario 6 - AWS EC2 to OCI

## Example

    AWS EC2
       |
       | Migration
       v
    OCI Compute

OCI Cloud Migrations supports migration of supported AWS EC2 workloads to OCI Compute.

## Steps

1. Inventory EC2 instances and dependencies.
2. Document VPC, subnets, security groups, storage, load balancers, DNS, and IAM dependencies.
3. Map the AWS architecture to OCI.
4. Build the target OCI architecture.
5. Establish required connectivity.
6. Configure the migration.
7. Migrate or replicate the workload.
8. Test Compute, storage, networking, and application functionality.
9. Perform final synchronization.
10. Switch application traffic to OCI.
11. Validate the workload.
12. Keep AWS available until acceptance.

---

# 13. Scenario 7 - Database Migration to OCI

Database migration requires additional planning because the database contains application state and business data.

## Example

    On-Premises Database
            |
            | Migration
            v
    OCI Database

OCI Database Migration supports database migration workflows including offline and online migration.

---

## Offline Migration

The source database is stopped or application writes are stopped during the migration.

    Stop Application Writes
            |
            v
    Copy / Export Data
            |
            v
    Load Target Database
            |
            v
    Validate Data
            |
            v
    Start Target
            |
            v
    Application Cutover

Use when the business can accept the required downtime.

---

## Online Migration

The source database continues operating while data is initially loaded and changes are continuously replicated.

    Initial Data Load
            |
            v
    Continuous Replication
            |
            v
    Source Continues Running
            |
            v
    Replication Lag Approaches Zero
            |
            v
    Stop Application Writes
            |
            v
    Final Synchronization
            |
            v
    Cutover

Use when downtime needs to be minimized.

## Database Migration Steps

1. Assess database type, version, size, and dependencies.
2. Determine whether offline or online migration is appropriate.
3. Validate source and target compatibility.
4. Prepare source and target databases.
5. Configure the migration.
6. Run migration validation.
7. Perform initial data migration.
8. Configure replication if using online migration.
9. Validate data.
10. Stop application writes before final synchronization.
11. Perform final synchronization.
12. Switch the application to the target database.
13. Test application transactions.
14. Keep the source database available according to the rollback plan.

---

# 14. Scenario 8 - Existing OCI Architecture to New OCI Architecture

Migration can also happen entirely within OCI.

## Example

Existing:

    Internet
       |
    Compute
       |
    Database

Target:

    Internet
       |
    Load Balancer
       |
    Web Subnet
       |
    App Subnet
       |
    Database Subnet

## Possible Reasons

- Improve security
- Remove unnecessary public exposure
- Introduce Load Balancer
- Separate application tiers
- Improve scalability
- Improve availability
- Modernize the architecture

## Steps

1. Document the existing OCI architecture.
2. Identify application and infrastructure dependencies.
3. Design the new OCI architecture.
4. Build the new VCN and required resources.
5. Deploy the application.
6. Migrate or synchronize data.
7. Test the new architecture.
8. Switch application traffic.
9. Monitor the new environment.
10. Decommission the old architecture after acceptance.

---

# 15. Connectivity Planning

Connectivity must be planned before migration.

| Connectivity | Typical Use |
|---|---|
| FastConnect | Dedicated private connectivity |
| Site-to-Site VPN | Encrypted connectivity over the internet |
| DRG | Connect OCI VCNs to external or private networks |
| Remote Peering | Connect OCI VCNs across regions |
| Public Internet | Only where appropriate and securely controlled |

Before migration, verify:

    Source -> Target Routing
    Target -> Source Routing
    DNS Resolution
    Required Ports
    Security Rules
    Firewall Rules
    Latency
    Bandwidth

---

# 16. Data Validation

A successful data transfer does not automatically mean that migration was successful.

Validate:

| Check | Purpose |
|---|---|
| Record counts | Confirm expected records exist |
| File counts | Confirm expected files exist |
| Checksums | Detect file differences |
| Sample records | Validate important records |
| Business reports | Confirm business totals |
| Database objects | Confirm schemas, tables, indexes, etc. |
| Replication lag | Confirm final synchronization |

---

# 17. Testing

Migration should be tested in stages.

    Dev
     |
     v
    QA
     |
     v
    UAT
     |
     v
    Production

Test:

### Infrastructure

- Compute
- Network
- Storage
- DNS
- Load Balancer
- Security

### Application

- Login
- Application functionality
- Database operations
- Reports
- External integrations

### Performance

Compare the target environment with the source baseline:

- CPU
- Memory
- Disk I/O
- Network latency
- Application response time
- Database response time

---

# 18. Backup, DR and Monitoring

The target environment should be protected before production cutover.

## Backup

- Configure scheduled backups.
- Verify backup completion.
- Test restore where required.

## Disaster Recovery

Document:

- Primary region
- DR region
- Replication method
- RTO
- RPO
- Recovery procedure

## Monitoring

Monitor:

- CPU
- Memory
- Disk
- Network
- Application errors
- Response time
- Database health
- Load Balancer health

Configure alarms and notifications for important conditions.

---

# 19. Cutover Plan

## Before Cutover

    [ ] Migration completed
    [ ] Data synchronized
    [ ] Target tested
    [ ] UAT completed
    [ ] Security approved
    [ ] Backup verified
    [ ] Monitoring active
    [ ] Rollback plan ready
    [ ] Required teams available

## Cutover

    1. Notify users
    2. Freeze application changes
    3. Stop application writes
    4. Complete final synchronization
    5. Validate target data
    6. Start target application
    7. Perform smoke tests
    8. Switch DNS / application traffic
    9. Perform business validation
    10. Start hypercare

---

# 20. Rollback Plan

Rollback should be defined before migration begins.

## Possible Rollback Triggers

- Data validation failure
- Critical application failure
- Security issue
- Major integration failure
- Performance significantly below the agreed baseline
- Cutover exceeds the approved downtime

## Rollback Flow

    Target Application
           |
           v
    Stop Target
           |
           v
    Restore Source Connectivity
           |
           v
    Start / Enable Source
           |
           v
    Switch Traffic
           |
           v
    Validate Source

The exact rollback procedure depends on the migration method and whether the source continued accepting changes during migration.

---

# 21. Go / No-Go Decision

Before production cutover, verify:

    [ ] Migration completed
    [ ] Data validation passed
    [ ] Application testing passed
    [ ] UAT approved
    [ ] Security approval completed
    [ ] Backup verified
    [ ] Monitoring active
    [ ] Rollback plan ready
    [ ] Required teams available
    [ ] Business owner approval received

If a critical requirement is not satisfied, the migration should not proceed until the issue is resolved or formally accepted by the appropriate owner.

---

# 22. Hypercare and Post-Migration

After cutover:

- Closely monitor the application and infrastructure.
- Track application and user issues.
- Compare performance with the original baseline.
- Verify backup and monitoring.
- Verify security configuration.
- Confirm business acceptance.

After the agreed rollback and retention period:

    Final Backup
         |
         v
    Remove Temporary Access
         |
         v
    Remove Temporary Migration Resources
         |
         v
    Decommission Source

---

# 23. Migration Documentation Template

For each migration, document:

    Migration Name:

    Application:

    Business Owner:

    Technical Owner:

    Source:

    Target:

    Source Region:

    Target Region:

    Migration Strategy:

    Migration Type:
    Offline / Online

    Migration Tool:

    Connectivity:

    Data Size:

    Expected Downtime:

    RTO:

    RPO:

    Migration Wave:

    Dependencies:

    Backup Plan:

    Validation Plan:

    Cutover Plan:

    Rollback Plan:

    Planned Migration Date:

    Actual Migration Date:

    Migration Result:

---

# 24. Migration Readiness Checklist

## Discovery

    [ ] Servers documented
    [ ] Applications documented
    [ ] Databases documented
    [ ] Storage documented
    [ ] Network documented
    [ ] Dependencies documented
    [ ] DNS documented
    [ ] External integrations documented
    [ ] Licences documented
    [ ] Performance baseline collected

## Target Environment

    [ ] OCI region confirmed
    [ ] Quotas confirmed
    [ ] Compartments created
    [ ] IAM configured
    [ ] VCN created
    [ ] Subnets created
    [ ] Routing configured
    [ ] Security configured
    [ ] Compute prepared
    [ ] Database prepared
    [ ] Storage prepared
    [ ] Load Balancer prepared
    [ ] Monitoring configured
    [ ] Backup configured

## Connectivity

    [ ] Routing verified
    [ ] DNS verified
    [ ] Required ports verified
    [ ] Firewall rules verified
    [ ] Security Lists / NSGs verified
    [ ] Bandwidth tested
    [ ] Latency tested

## Migration

    [ ] Migration strategy selected
    [ ] Migration tool selected
    [ ] Backup completed
    [ ] Data migration completed
    [ ] Replication healthy if applicable
    [ ] Data validated
    [ ] Application tested
    [ ] UAT completed

## Cutover

    [ ] Maintenance window confirmed
    [ ] Users notified
    [ ] Change freeze active
    [ ] Final synchronization completed
    [ ] Data validation completed
    [ ] Target application healthy
    [ ] Monitoring active
    [ ] Rollback ready
    [ ] Business owner available
    [ ] Go / No-Go approved

## Post-Migration

    [ ] Hypercare started
    [ ] Application monitored
    [ ] Performance verified
    [ ] Security verified
    [ ] Backup verified
    [ ] DR verified
    [ ] Business acceptance received
    [ ] Source retained for required period
    [ ] Temporary resources removed
    [ ] Source decommissioned after approval
    [ ] Documentation updated

---

# 25. Success Criteria

The migration is complete when:

    [ ] All in-scope workloads are running in the target
    [ ] Data validation is successful
    [ ] No critical application defects remain
    [ ] Downtime stayed within the approved window
    [ ] RTO/RPO requirements were satisfied
    [ ] Performance meets the agreed baseline
    [ ] Security review is complete
    [ ] Backup is working
    [ ] DR requirements are satisfied
    [ ] Monitoring and alerting are active
    [ ] Business owner has accepted the migration
    [ ] Rollback window has completed
    [ ] Source environment can be safely decommissioned

---

# 26. Key Points to Remember

    Migration is not just copying a server.

    Migration =
    Application
    + Data
    + Network
    + Security
    + IAM
    + DNS
    + Dependencies
    + Backup
    + Monitoring
    + Testing
    + Cutover
    + Rollback

The general migration flow is:

    Discover
        |
        v
    Assess
        |
        v
    Choose Strategy
        |
        v
    Design
        |
        v
    Build
        |
        v
    Connect
        |
        v
    Migrate
        |
        v
    Test
        |
        v
    Cutover
        |
        v
    Validate
        |
        v
    Hypercare
        |
        v
    Decommission

For OCI, remember the major migration approaches:

    VMware / AWS EC2
            |
            v
    OCI Cloud Migrations

    Database Migration
            |
            v
    OCI Database Migration

    On-Premises Connectivity
            |
            v
    FastConnect / VPN + DRG

    OCI Network Connectivity
            |
            v
    DRG / Remote Peering

    Application Strategy
            |
            v
    Rehost / Replatform / Refactor
    Repurchase / Retain / Retire
