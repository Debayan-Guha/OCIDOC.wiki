***Note :*** **Its all about segregating duties in the cloud.**

# Why We Need Segregation (Compartments)

* **Security (IAM Policies)**

  By separating resources into different compartments, you can control **who can access what**.

  * **Network Admins**
    - Can manage VCNs, Security Lists, and Gateways in the `amazon-networking` compartment.
    - Cannot see or delete databases or servers.

  * **App Developers**
    - Can create instances and storage buckets in the `amazon-compute-storage` compartment.
    - Cannot accidentally change firewall rules or open ports to the internet.

* **Preventing Accidental Downtime**

  If everything is in one big compartment, a simple mistake can cause major issues.

  - Example: A developer deletes an "unused" VCN.  
  - Impact: This could crash all servers and databases connected to that network.

  Separating networking resources creates a **safety buffer** around critical infrastructure.

* **Resource Organization**

  As your project grows, managing resources becomes complex.

  - Networking resources are usually **static** ("set it and forget it").
  - Compute resources are **dynamic** (created/deleted frequently).

  Keeping them separate:
  - Keeps the dashboard clean  
  - Makes resources easier to find and manage  

* **Billing and Cost Tracking**

  Segregation helps in better cost visibility.

  - You can track:
    - Network traffic costs separately
    - Compute (server) costs separately

  Example:
  - Run cost reports for the `amazon-networking` compartment to analyze **data transfer expenses** clearly.

---

# How to create VCN

- **Step 1:** Click the Navigation Menu , go to Networking, and select Virtual Cloud Networks.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ac5eece8-d593-4bd1-8030-822514a22c9c" />

- **Step 2:** Click the Start VCN Wizard button.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/07c81228-202b-4706-bf9c-555c4c70e903" />

- **Step 3:** Select Create VCN with Internet Connectivity and click Start VCN Wizard. (This is the best option because it sets up your internet access and firewalls automatically).
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/76633717-1091-45f3-9dbd-2204039d7f92" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d990b71b-11f0-4c38-b2fe-07fa206546a3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/371083b4-6099-4326-8a41-5d65a886b927" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/24aa1ecd-4066-44e1-b42d-af58b54f12db" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b409c4d7-8305-479c-b96f-667b40edb800" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6695fdff-d2d2-421f-a7d9-9610c18ce8b5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cd104707-f51a-433f-ac1f-9c79adc7cd14" />
