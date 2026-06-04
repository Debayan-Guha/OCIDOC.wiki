# Problem 
You have a Production VM (Prod) in a public subnet and a Development VM (Dev) in a private subnet within the same VCN. When you try to ping the Dev VM's private IP address from the Prod VM, the ping fails with no response.

## Solution

* **step 1 :** Check Prod VM Egress Rules. 

**Add if missing :-**

| Setting | Value |
| :--- | :--- |
| **Destination** | `10.0.1.5/32` |
| **IP Protocol** | ICMP |

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7a117129-df88-4cd5-a05d-326fc5542f0e" />


* **step 2 :** Check Dev VM Ingress Rules

**Add if missing :-**

| Setting | Value |
| :--- | :--- |
| **Source** | `10.0.0.164/32` |
| **IP Protocol** | ICMP |

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/faf9fc2a-0337-478d-8b14-a8f70326950c" />

* **Step 3 :** Verify Both Subnets are in Same VCN
  - If different VCNs → Need Local Peering Gateway (LPG)
  - If same VCN → Routing works automatically

# Fix
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3626f46b-636d-44fa-adbc-1ed47f8ce770" />




