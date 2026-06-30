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






### Policy Scenarios and Behavior

#### Policy Syntax Examples

**1. Network Administrator**

Allow the **NetworkAdmins** group to fully manage all networking resources inside the **Networking** compartment.

```text
Allow group NetworkAdmins to manage virtual-network-family in compartment Networking
```

**2. Using Compartment OCID**

Instead of the compartment name, you can also use its OCID.

```text
Allow group TestDebGroup to use virtual-network-family in compartment id <compartment_OCID>
```

**3. Using Compartment Path**

When referring to nested compartments, specify the complete path.

```text
Allow group TestDebGroup to use virtual-network-family in compartment St_practice:St_practice1:flipkart
```

**4. Managing Compartments**

This policy allows the group to manage compartments inside the specified compartment.

```text
Allow group TestDebGroup to manage compartments in compartment St_practice1:flipkart:network
```

#### Policy Scope and Behavior

A. **Scenario: Writing a Policy from a Parent Compartment**

Suppose the compartment hierarchy is:

```text
Tenancy
└── St_practice1
    └── flipkart           ← Policy is created here
        ├── hub_network_flipkart
        └── hub_compute_and_storage_flipkart
```

Now create this policy inside the **flipkart** compartment.

```text
Allow group groupName to manage instance-family in compartment St_practice1:flipkart:hub_compute_and_storage_flipkart
```

1. **What does this policy affect?**

✅ Only:

```text
hub_compute_and_storage_flipkart
```

❌ It does NOT affect:

```text
hub_network_flipkart
```

If you also want access to **hub_network_flipkart**, you must write another policy.

2. **Why do we use the full path?**

The policy is stored in **flipkart**, but it targets a different compartment.

Therefore OCI must know exactly which compartment you mean.

<img width="751" height="499" alt="image" src="https://github.com/user-attachments/assets/d5445b58-4d89-4d0a-bf0a-32f48fd19b8c" />
<img width="751" height="499" alt="image" src="https://github.com/user-attachments/assets/18174a6f-2202-44ae-b306-c38ab01cc1a2" />


**Remember**

- **Dropdown** = Where the policy is stored.
- **Policy statement** = Which compartment receives the permission.

3. **What if the policy targets the same compartment?**

Suppose the policy is created inside **flipkart** and the target is also **flipkart**.

```text
Allow group groupName to manage instance-family in compartment St_practice1:flipkart
```

Then the permission applies to:

```text
✓ flipkart
✓ hub_compute_and_storage_flipkart
✓ hub_network_flipkart
```

This happens because permissions automatically flow from a parent compartment to all of its child compartments.

4. **Which compartment name should I write?**

**Case 1 — Same Compartment**

Policy location = Target compartment.

```text
Allow group X to manage instances in compartment flipkart
```

Only the compartment name is enough.

**Case 2 — Different Compartment**

Policy location ≠ Target compartment.

Use the complete hierarchy.

```text
Allow group X to manage instances in compartment St_practice1:flipkart:hub_compute_and_storage_flipkart
```

**Rules to Remember**

- Same compartment → Use only the compartment name.
- Different compartment → Use the full compartment path.
- A policy written for a parent compartment automatically applies to all of its child compartments.
- A policy written for one child compartment does not apply to its sibling compartments. Each sibling requires its own policy.









### Limitations
OCI limits IAM policy statements to 500 per compartment hierarchy path (root to leaf), not per compartment. Root policies count against all paths, so place policies at leaf compartments and use TBAC(Tag-Based Access Control) for scale.

***Scenario 1: Policies at Root (BAD for scaling)***
```
Root Compartment: 300 policy statements
Comp A: 100 policy statements
Comp D (leaf): 100 policy statements

Root (300 Policies)
│
├── Compartment A (100 Policies)
│   │
│   └── Compartment D (100 Policies)
│
└── Compartment B (0 Policies)
    │
    └── Compartment E (0 Policies)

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

Root (10 Policies)
│
├── Compartment A (10 Policies)
│   │
│   └── Compartment D (100 Policies)
│
└── Compartment B (0 Policies)
    │
    └── Compartment E (0 Policies)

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


