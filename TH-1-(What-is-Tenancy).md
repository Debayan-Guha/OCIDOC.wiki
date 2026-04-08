# What is Tenancy?
Tenancy is the secure and isolated partition within OCI that is created when you signup for an OCI account.It  is the root container for all cloud ressources.
Every OCI account has exactly 1 root tenancy.It contains all your compartments,users,groups and resources.

*1 OCI Account = 1 Tenancy = 1 Root Comaprtment*

*Tenancy Hierarchy*
```
TENANCY (Root Container)
│
├── ROOT COMPARTMENT (Auto-created, same name as tenancy)
│   │
│   ├── COMPARTMENT: "Production"
│   │   ├── Sub-compartment: "Production-Frontend"
│   │   │   ├── Web Server VM
│   │   │   └── Load Balancer
│   │   └── Sub-compartment: "Production-Database"
│   │       ├── Database System
│   │       └── Block Storage
│   │
│   ├── COMPARTMENT: "Development"
│   │   ├── Dev VM-1
│   │   ├── Dev VM-2
│   │   └── Dev Database
│   │
│   ├── COMPARTMENT: "Testing"
│   │   ├── Test VM
│   │   └── Test Environment
│   │
│   └── COMPARTMENT: "Networking"
│       ├── VCN (Virtual Cloud Network)
│       ├── Subnets
│       └── Security Lists
```

*Note:-* Compartments must be created inside an existing compartment.You cannot create a compartment outside or alongside the root. The root compartment is the top most container.

*Summary Diagram*
```


                    🏢 TENANCY (Your Account)
                           │
                    🚪 ROOT COMPARTMENT
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
    📁 PROD             📁 DEV              📁 NETWORKING
    Compartment         Compartment          Compartment
        │                  │                  │
    ┌───┴───┐              │              ┌───┴───┐
    │       │              │              │       │
  App VM   DB            Dev VM         VCN    Subnet
```