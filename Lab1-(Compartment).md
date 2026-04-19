# Compartment
A compartment is a logical container used to organized and isolate cloud resources. It is the primary way to achieve the segregation of services and resources in OCI.

## OCI Compartment Hierarchy

| Level | Name | Purpose |
| :--- | :--- | :--- |
| **Root** | Tenancy (Root) | The top-level container for all OCI resources. |
| **Parent** | Application Compartment | Isolates a specific project or business app (e.g., `App_Finance`). |
| **Child** | Service Compartment | Segregates specific services within that app (e.g., `Database`, `Network`, `Compute`). |

```
OCI Compartment Structure Example

Root (Tenancy)
└── App_Commerce (Application Compartment)
    ├── Networking_Svc (Service Compartment)
    ├── Database_Svc (Service Compartment)
    └── Frontend_Svc (Service Compartment)
```


***Note :-*** We can create only 6 nested compartments inside a compartment (excluding the root)

## How to create Comapartment
* **Step 1 :** Open burger menu
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/ebc75b50-4d33-4a18-a07e-5b2fb829d1a2" />

* **Step 2 :** Go to Identity & Security: Under the Identity section, select Compartments.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/c2e165a6-f4d2-4526-a278-a3adecb3f61c" />

* **Step 3 :** Click create Compartment.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/c3e57b88-a247-4cea-bfaa-2c4d4371bfb8" />

* **Step 4 :** Select the parent compartment inside which you want to create Application compartment.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/b246175a-561d-4b05-9088-04f975ce93b8" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/35a194e8-19d3-4fab-87bf-d7edca28e03c" />

* **Step 5 :** To create a Service Compartment, select the **Application Compartment** as the **Parent Compartment**. This makes the Service Compartment a child of the Application Compartment, establishing the proper hierarchy for your resources.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/c6a8e98f-ce40-47a7-ad8b-ab2b61c4adb6" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/b88a2474-64e2-4d55-8560-07b7545f976c" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/3e8015ca-1e18-4e90-95ca-68ff75440814" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/ed69cbae-1602-45f5-b3d4-112c480b7594" />

