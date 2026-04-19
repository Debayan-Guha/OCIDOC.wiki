# Identity and Access Management (IAM) Policies
In Oracle Cloud Infrastructure (OCI), Identity and Access Management (IAM) is the framework that ensures the right people and resources have access to the right services. OCI is Secure by Default, meaning a user has zero permissions until a policy is explicitly written for their group.

## Policy
A policy is a document that specifies who can access which resources, and at what level.

***The Four Policy Verbs***
Verbs define the level of access. They are cumulative (each higher level includes the lower ones).

| Verb | Access Level | Description |
| :--- | :--- | :--- |
| **Inspect** | Minimum | List resources without seeing metadata or confidential information. |
| **Read** | Basic | Includes **Inspect** plus the ability to view detailed metadata and actual data. |
| **Use** | Intermediate | Includes **Read** plus the ability to work with existing resources (e.g., stop/start a VM). |
| **Manage** | Full | All permissions, including creating, updating, and deleting resources. |

***Key Characteristics of Policies***
| Property | Details |
| :--- | :--- |
| **Attachment** | Policies can be attached to the **Tenancy (Root)** or a **Compartment**. |
| **Inheritance** | A policy applied to a parent compartment automatically applies to all sub-compartments. |
| **Global Scope** | Policies are global; they apply across all regions within your tenancy. |
| **Allow-Only** | You can only "Allow" access. There are no "Deny" statements (the default is already Deny). |
| **Resource Types** | You can specify individual resources (e.g., `instances`) or families (e.g., `instance-family`). |

***Policy Components (The "Who, What, Where")***
*   **Subject**: The **Group** or **Dynamic Group** (Never an individual user).
*   **Verb**: The action allowed (**Inspect, Read, Use, Manage**).
*   **Resource-Type**: What you are accessing (e.g., `vpus`, `buckets`, `all-resources`).
*   **Location**: Where the resource sits (**tenancy** or **compartment <name>**).
*   **Conditions (Optional)**: Specific rules using `where` (e.g., `where request.region='us-ashburn-1'`).

***IAM policies can be applied and managed at 2 primary levels :***
* **Tenancy Level(Root Level) :-** Poilices applies here have the broadest scope.They apply to every resource accross the entire OCI account.
  * **Scope :-** The entire tenancy , including all child compartments.
  * **Management :-** Only members of the default **Administrators** group can create , update ,delete policies.
  * **Syntax :-** ```Allow <group> to <verb> <resource> in tenancy```
* **Compartment Level :-** Policies applied at this level are scoped only to a specific folder and its descendants.
  * **Scope :-** Limited to the resources wwithin that specific compartment and any sub compartments nested inside it `upto 6 levels deep`.
  * **Management :-** Can be managed by anyone with the `manage policy` permission for that specific compartment.
  * **Syntax :-** ```Allow <group> to <verb> <resource> in compartment <compartment_name>```

### what is Resource in the Policy
Resource-types are fixed by Oracle. You cannot create custom resource-types.(Inbuilt / Pre-defined)

| Service Category | Family Resource-Type (`-family`) | Examples of Individual Resource-Types |
|------------------|----------------------------------|----------------------------------------|
| **Core (Compute)** | `instance-family` | `instances`, `instance-images`, `volume-attachments`, `instance-pools` |
| **Core (Network)** | `virtual-network-family` | `vcns`, `subnets`, `route-tables`, `security-lists`, `load-balancers`, `drgs`, `ipsec-connections` |
| **Core (Storage)** | `volume-family` | `volumes`, `volume-backups`, `boot-volumes`, `volume-groups` |
| | `object-family` | `buckets`, `objects` |
| | `file-family` | `file-systems`, `mount-targets` |
| **Database** | `database-family` | `db-systems`, `autonomous-databases`, `backups` |
| **Containers** | `cluster-family` | `clusters`, `node-pools` |
| **Serverless** | `fn-family` | `functions`, `applications` |
| **API Gateway** | `apigateway-family` | `api-gateways`, `deployments` |
| **Security** | `vaults-family` | `vaults`, `keys`, `secrets` |
| **Observability** | `monitoring-family` | `alarms`, `metrics` |
| **Notifications** | `ons-family` | `ons-topics`, `ons-subscriptions` |
| **Identity (IAM)** | *No Family* | `users`, `groups`, `compartments`, `policies`, `dynamic-groups` |
| **DNS** | `dns` | `zones`, `records` |
| **Cache (Redis)** | `redis-family` | `redis-clusters`, `oci-cache-users` |
| **Special** | `all-resources` | Every OCI resource type |



### Examples

1. Network Administrator

Allows a group to manage all networking components in a specific compartment.
```
Allow group NetworkAdmins to manage virtual-network-family in compartment Networking
```
```
Allow group TestDebGroup to use network in compartment id <compartment_OCID>
```
```
Allow group TestDebGroup to use network in compartment St_practice:St_practice1:flipkart
```
2. Give permission to THE COMPARTMENT ITSELF
```
Allow group TestDebGroup to manage compartments in compartment St_practice1:flipkart:network
```
3. Writing policy of child compartment but at parent level(Here parent is flipkart)
<img width="751" height="499" alt="image" src="https://github.com/user-attachments/assets/be09e75c-d1a8-4289-9124-5651f37586e6" />
<img width="751" height="499" alt="image" src="https://github.com/user-attachments/assets/5b4cd7a6-555d-499a-8ea8-651228e81afa" />

```
Allow group groupName to manage instance-family in compartment St_practise1:flipkart:hub_compute_and_storage_flipkart
This policy:
i.Only applies to hub_compute_and_storage_flipkart
ii.Does NOT automatically apply to other children like hub_network_flipkart
iii.Must be explicitly written for each child compartment you want to manage
```
```
Important: The dropdown does NOT mean:
❌ The policy only applies to flipkart compartment
❌ The policy automatically affects child compartments
❌ You cannot target other compartments

How It Works:
Dropdown Selection: flipkart (Policy Location)
         │
         │ You write policy statement:
         │ "Allow group X to manage instance-family 
         │  in compartment St_practise1:flipkart:hub_compute..."
         │
         ▼
    Policy is stored here (flipkart)
         │
         │ But the policy RULE points to:
         ▼
    hub_compute_and_storage_flipkart (Target)

note:- The dropdown = where policy lives. The policy statement = what it actually does and where.
```
```
What happens with this policy:
"Allow group groupName to manage instance-family in compartment St_practise1:flipkart"
When you create this policy at the flipkart level (dropdown = flipkart)
It apply to:-
i.flipkart compartment itself
ii.hub_compute_and_storage_flipkart (child)
iii.hub_network_flipkart (child)
```
```
Where is the policy created (attached)?
                    │
                    ▼
         Is the target the SAME compartment?
                    │
            ┌───────┴───────┐
            YES             NO
            │               │
            ▼               ▼
    Use just name    Is target a DIRECT CHILD?
                    │               │
            ┌───────┴───────┐       │
            YES             NO      │
            │               │       │
            ▼               ▼       │
    Use just name    Use FULL PATH  │
                    (from tenancy)  │
                                    │
                          For same compartment?
                                    │
                                    ▼
                            Already covered above

example: Allow group X to manage instances in compartment cloudskill(root tenancy):St_practise1:flipkart:hub_compute_and_storage_flipkart
```
***Note :*** ** In OCI, if your policy is located in a different compartment than the one it is targeting, you must provide the full hierarchical path so the policy engine can find it.**

### Limitations
OCI limits IAM policy statements to 500 per compartment hierarchy path (root to leaf), not per compartment. Root policies count against all paths, so place policies at leaf compartments and use TBAC(Tag-Based Access Control) for scale.

***Scenario 1: Policies at Root (BAD for scaling)***
```
Root Compartment: 300 policy statements
Comp A: 100 policy statements
Comp D (leaf): 100 policy statements

Total on Path (Root → A → D) = 300 + 100 + 100 = 500 ✓ (AT LIMIT)
Total on Path (Root → B → E) = 300 + 0 + 0 = 300 ✓ (OK)

Problem: Root's 300 policies affect ALL paths!
You cannot add ANY policy to ANY compartment without checking ALL paths.
```
***Scenario 2: Policies at Leaf (GOOD - Recommended)***
```
Root Compartment: 10 policy statements
Comp A: 10 policy statements
Comp D (leaf): 100 policy statements

Total on Path (Root → A → D) = 10 + 10 + 100 = 120 ✓ (OK)
Total on Path (Root → B → E) = 10 + 0 + 0 = 10 ✓ (OK)

Benefit: Each path has its own budget of 500.
Leaf policies only affect ONE path.
```

### How to create Policy
* **Step 1 :** Click the Navigation Menu (hamburger icon) > Identity & Security > Policies.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/ebc75b50-4d33-4a18-a07e-5b2fb829d1a2" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/ac4be9e1-6d8c-4859-a8f4-b730196c05cf" />

* **Step 2 :** Click the create policy
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/d21a15c7-3629-4e44-b01a-fa0c98d46ae7" />

* Step 3- Select the compartment inside which we want to create policy, after that click on create policy
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/75121fef-8ba0-4299-8350-2998af9f31e1" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/13f8e53d-b106-4839-8981-3cc1acb6aad7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ca872db4-6fb1-4d21-b6cf-6a5f4bcdfe8b" />


