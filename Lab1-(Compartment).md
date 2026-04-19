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
* Step 1- Login to the OCI Console
* Step 2 - Select burger menu
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/def92c63-c189-4173-990c-0a3bad96c84e" />

* Step 3- Select Identity & Security, and then under that, click Compartments. 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2c406e93-ea9b-4fb1-a33c-a1dd303e2815" />

* Step 4- To create application compartment go to root compartment(we are using St_practise1 as root which is not a root. As we are using SHA account they create me as user and assign that compartment) inside that click on create compartment

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c72343a6-261a-4e6d-a965-250a670e97d7" />

* Step 5- To Create compartment, we have to provide the following details:
  * Name: Enter a unique name for the new compartment. This name must be unique within its parent compartment and can contain letters, numbers, periods, hyphens, and underscores.
  * Description: Enter a friendly description for the compartment.
  * Parent Compartment: Choose where this compartment will reside (often the root compartment for new applications).
  * Click Create Compartment to finalize the creation.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/77418d3f-f4a8-4636-8cf0-9b061d8f344a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3bec73de-eec2-4dc3-bde1-9e53d6c4ef09" />

* Step 6- When creating a service compartment, first navigate into the application compartment(parent compartment). From there, click Create Compartment. On the create compartment page, provide the name and description for the service(child)compartment, ensuring that the parent compartment is set to your application compartment.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3bec73de-eec2-4dc3-bde1-9e53d6c4ef09" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4b23c319-037c-4228-8ccd-7e176aaa186b" />


