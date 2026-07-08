# 1. In Terraform, should a module automatically create and connect related resources internally, or should it expose resource outputs and let the calling module wire everything together? Why a Single `networking` Module Becomes Tightly Coupled


Current structure:

```text
modules/networking/
├── gw_module.tf
├── rt_module.tf
├── sl_module.tf
├── subnet_module.tf
└── vcn_module.tf
```

Although the files are separated, they all belong to **one Terraform module**.

When Terraform sees:

```hcl
module "networking" {
  source = "../../../modules/networking"
}
```

it loads **every `.tf` file** inside the `modules/networking` directory.

That means all of these resources are part of the same module:

```text
VCN
│
├── Gateway
├── Route Table
├── Security List
└── Subnet
```

Every resource is packaged together.



What is the problem?

Suppose you only want to create a **Security List**.

You might expect to write:

```hcl
module "security_list" {
  source = "../../../modules/networking"
}
```

However, Terraform will still load:

```text
vcn_module.tf
gw_module.tf
rt_module.tf
sl_module.tf
subnet_module.tf
```

Because they are all in the same module.

As a result, Terraform expects variables for resources you don't even want to create.

For example:

```text
vcn_cmp_id
vcn_display_name
igw_cmp_id
nat_cmp_id
rt_cmp_id
subnet_cmp_id
...
```

Even though your goal is only to create a Security List.

This is called **tight coupling**.

A module should ideally have a single responsibility.

If a Security List module requires VCN, Gateway, Route Table, and Subnet variables just to work, the module is no longer independent.



How a Loosely Coupled Design Looks

Instead of combining everything into one module, split each resource into its own dedicated module.

```text
modules/
├── vcn/
├── gateway/
├── route_table/
├── security_list/
└── subnet/
```

Now each module performs only one job.

Example:

```hcl
module "vcn" {
  source = "../../../modules/vcn"
}
```

Creates only a VCN.

```hcl
module "gateway" {
  source = "../../../modules/gateway"
}
```

Creates only Gateways.

```hcl
module "route_table" {
  source = "../../../modules/route_table"
}
```

Creates only Route Tables.

```hcl
module "security_list" {
  source = "../../../modules/security_list"
}
```

Creates only Security Lists.

```hcl
module "subnet" {
  source = "../../../modules/subnet"
}
```

Creates only Subnets.

Each module is completely independent.



How Modules Communicate

Instead of directly referencing resources inside another module, each module exposes outputs.

Example:

```text
VCN
 ↓
vcn_id
```

The Gateway module receives `vcn_id` as an input.

```text
Gateway
 ↓
gateway_id
```

The Route Table module receives `gateway_id`.

```text
Route Table
 ↓
route_table_id
```

The Subnet module receives `route_table_id`.

```text
Subnet
```

No module knows how another module is implemented internally.

Each module only knows the values (IDs) it receives.



Dependency Injection

Instead of writing:

```text
Subnet
    ↓
Looks inside Route Table module
```

You write:

```text
Subnet

Receives:

route_table_id
security_list_ids
vcn_id
```

as input variables.

The Subnet module doesn't care **where** those IDs came from.

They could come from:

- A Route Table created by Terraform
- A Route Table created manually in OCI
- A Route Table from another Terraform workspace
- A Route Table from another team

As long as it receives the correct OCID, it works.

This design is called **Dependency Injection**.

The caller (environment) is responsible for wiring modules together.



Benefits of Loose Coupling

- Every module has one clear responsibility.
- Modules are easier to understand.
- Modules are easier to test independently.
- Modules can be reused in different projects.
- Infrastructure becomes easier to maintain as it grows.
- Existing OCI resources can easily be reused.
- Modules are not tightly dependent on each other's implementation.



Real Production Architecture

A typical production Terraform repository looks like this:

```text
modules/
├── compartment/
├── vcn/
├── gateway/
├── route_table/
├── security_list/
├── subnet/
├── compute/
├── block_volume/
├── load_balancer/
├── bastion/
├── dns/
└── object_storage/
```

Each folder represents **one independent Terraform module**.

The environment layer is responsible for connecting these modules together.



Recommendation

Avoid keeping everything inside a single:

```text
modules/networking/
```

module.

Instead, flatten the structure into dedicated modules:

```text
modules/
├── compartment/
├── vcn/
├── gateway/
├── route_table/
├── security_list/
├── subnet/
├── compute/
├── block_volume/
├── load_balancer/
└── object_storage/
```

This architecture is commonly used in mature Terraform codebases because it is:

- Loosely coupled
- Highly reusable
- Easier to troubleshoot
- Easier to test
- Easier to maintain
- Easier to extend as infrastructure grows

For long-term projects and production environments, this is the recommended approach.

---

# 2. Why didn't I use for_each to create all VCNs dynamically?

Using `for_each` is a good choice only when all resources have a similar structure.

In this project, each VCN can have a completely different network design.

Example:

VCN 1
- Internet Gateway
- 2 Public Subnets
- 1 Private Subnet
- 2 Route Tables
- 3 Security Lists

VCN 2
- NAT Gateway
- Service Gateway
- 1 Private Subnet
- No Public Subnet
- Different Route Tables
- Different Security Lists

Since each VCN has different requirements, using a single `for_each` would require many optional variables, conditional expressions, and null checks. This makes the code difficult to understand, maintain, and troubleshoot.

Instead, I use reusable Terraform modules (VCN, IGW, NAT Gateway, Route Table, Security List, Subnet, etc.) and explicitly compose each VCN by calling the required modules.

Benefits:
- Easier to read.
- Easier to troubleshoot.
- Dependencies are clear (module.vcn.vcn_id, module.igw.igw_id, etc.).
- Each VCN can have a completely different architecture without adding complex logic.
- Modules remain reusable while the infrastructure definition stays explicit.

Rule of thumb:
- Use `for_each` when multiple resources have the same architecture and differ only in configuration values.
- Use explicit module calls when each infrastructure topology is different.