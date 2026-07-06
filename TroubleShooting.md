# 1. In Terraform, should a module automatically create and connect related resources internally, or should it expose resource outputs and let the calling module wire everything together?

This is one of the biggest design decisions in Terraform. Almost every experienced DevOps engineer eventually reaches this question.

The answer depends on **how reusable you want your module to be.**

There are two approaches.

**Approach 1 — Internal Referencing (Tightly Coupled)**

The module creates everything and automatically connects resources together.

```text
Networking Module

├── VCN
├── Internet Gateway
├── NAT Gateway
├── Route Tables
├── Security Lists
└── Subnets

          │
          │
          ▼

Subnet
   │
   ├── Automatically uses Public Route Table
   ├── Automatically uses Security List
   └── Automatically uses VCN
```

**Example**

```terraform
route_table_id = oci_core_route_table.public.id

security_list_ids = [
  oci_core_security_list.public.id
]
```

The user only provides

```terraform
subnet_name
cidr
```

Everything else is handled by the module.

**Advantages**

- Very easy to use.
- Minimal configuration.
- No need to wire resources manually.
- Good for small projects.

Example

```terraform
module "networking" {
  vcn_name = "prod"
}
```

Done.

**Disadvantages**

Very inflexible.

Suppose tomorrow the requirements become

```text
2 Public Route Tables

3 Private Route Tables

10 Security Lists

25 Subnets
```

Now Terraform has no idea which Route Table should be attached to which Subnet.

Example

```text
Public Route Table 1 ?

Public Route Table 2 ?

Private Route Table ?
```

The same problem exists for Security Lists.

```text
Subnet A

Should attach

SL1
SL2

or

SL3 ?
```

The module cannot guess the correct relationship.

Internal referencing starts breaking as the infrastructure grows.

**Approach 2 — External Wiring (Loose Coupling)**

The module only creates resources.

It never assumes relationships.

```text
Networking Module

Creates

VCN

Public Route Table

Private Route Table

Security Lists

Outputs

vcn_id

public_route_table_id

private_route_table_id

security_list_ids
```

Another module (or the root module) decides how resources are connected.

Example

```terraform
module "subnet" {

  route_table_id = module.networking.public_route_table_id

  security_list_ids = [
    module.networking.web_security_list_id
  ]

}
```

Everything is explicit.

**Advantages**

- Maximum flexibility.
- Easy to scale.
- Easy to troubleshoot.
- Easy to reuse.
- Production-ready design.

Suppose tomorrow the infrastructure becomes

```text
20 Route Tables

50 Security Lists

100 Subnets
```

No problem.

The caller explicitly chooses every relationship.

Example

```text
Subnet A

↓

Public Route Table

↓

Security List 1

↓

Security List 2
```

Another subnet

```text
Subnet B

↓

Private Route Table

↓

Security List 5

↓

Security List 8
```

Everything is configurable.

**Disadvantages**

Requires slightly more configuration.

Instead of

```terraform
module "networking"
```

you write

```terraform
module.networking.public_route_table_id

module.networking.private_route_table_id

module.networking.security_list_id
```

Although this is a little more work, it provides complete control.

**Why Large Companies Prefer External Wiring**

Imagine a real production environment.

You create

```text
VPC / VCN
```

Then

```text
10 Route Tables
```

Then

```text
30 Security Groups / Security Lists
```

Then

```text
100 Subnets
```

Should Terraform automatically decide

```text
Subnet 15

↓

Route Table 3

↓

Security List 12
```

Impossible.

Only the infrastructure engineer knows the architecture.

Therefore, production Terraform never hides these relationships.

**Real Industry Architecture**

```text
modules/

networking/

    Creates

        VCN

        Internet Gateway

        NAT Gateway

        Route Tables

        Security Lists

Outputs

vcn_id

igw_id

nat_id

public_route_table_id

private_route_table_id

security_list_ids
```

Then

```text
modules/

compute/

Uses

vcn_id

subnet_id

security_list_ids
```

Then

```text
modules/

database/

Uses

private_subnet

security_list_ids
```

Every module is independent.

**Why Internal Referencing Eventually Becomes a Problem**

Suppose your networking module creates

```text
Public Route Table

Private Route Table
```

Your subnet resource contains

```terraform
route_table_id = (
  var.subnet_type == "public"
  ? oci_core_route_table.public.id
  : oci_core_route_table.private.id
)
```

Initially this looks clean.

Six months later someone asks for

```text
Two Public Route Tables
```

Now what?

```text
Public Route Table 1 ?

Public Route Table 2 ?
```

Terraform cannot decide.

Exactly the same issue occurs with Security Lists.

Example

```text
Subnet A

↓

SL1

Subnet B

↓

SL2

Subnet C

↓

SL1 + SL3

Subnet D

↓

SL4
```

There is no generic logic that can determine these relationships.

**Golden Rule**

A resource should only create itself.

It should **not** decide who consumes it.

Examples

- VCN module → Creates a VCN.
- Route Table module → Creates Route Tables.
- Security List module → Creates Security Lists.
- Subnet module → Creates Subnets.

The **root module** decides how everything is connected.

**OCI Example**

Networking Module

Outputs

```text
public_route_table_id

private_route_table_id

web_security_list_id

db_security_list_id
```

Subnet configuration

```terraform
module "subnets" {

  web = {

    route_table_id = module.networking.public_route_table_id

    security_list_ids = [
      module.networking.web_security_list_id
    ]

  }

  db = {

    route_table_id = module.networking.private_route_table_id

    security_list_ids = [
      module.networking.db_security_list_id
    ]

  }

}
```

The networking module never needs to know which subnet is a Web subnet or a Database subnet.

It simply exposes resources.

The caller decides how to use them.

**Troubleshooting Perspective**

Internal Referencing

```text
Subnet

↓

Why is it using this Route Table?

↓

Need to inspect module internals.

↓

Need to understand hidden logic.

↓

Harder to debug.
```

External Wiring

```text
Subnet

↓

route_table_id

=

module.networking.public_route_table_id

↓

Immediately visible.

↓

Easy to trace.

↓

Easy to change.
```

This is why production Terraform is generally much easier to troubleshoot when relationships are explicit.

**Industry Best Practice**

| Component | Module Creates It? | Relationship Decided By |
|-----------|--------------------|-------------------------|
| VCN | ✅ Yes | Root Module |
| Internet Gateway | ✅ Yes | Root Module |
| NAT Gateway | ✅ Yes | Root Module |
| Route Table | ✅ Yes | Root Module |
| Security List | ✅ Yes | Root Module |
| Subnet | ✅ Yes | Root Module |
| Compute Instance | ✅ Yes | Root Module |
| Load Balancer | ✅ Yes | Root Module |

**Recommendation**

If your goal is to learn Terraform properly, improve troubleshooting skills, and write production-quality modules, prefer **External Wiring (Loose Coupling)**.

Keep the Networking module responsible only for creating networking resources.

Expose outputs such as

- `vcn_id`
- `public_route_table_id`
- `private_route_table_id`
- `security_list_ids`

Then let the root module decide which Route Table and Security List each Subnet should use.

This approach is followed by most production Terraform code because it is:

- Easier to understand
- Easier to troubleshoot
- Easier to extend
- Easier to reuse
- Better suited for large-scale infrastructure