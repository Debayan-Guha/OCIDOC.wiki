***Note :*** **Its all about segregating duties in the cloud.**

# Why We Need Segregation (Compartments)

* **Security (IAM Policies)**

  By separating resources into different compartments, you can control **who can access what**.

  * **Network Admins**
    - Can manage VCNs, Security Lists, and Gateways in the `hub_network_compartment` compartment.
    - Cannot see or delete databases or servers.

  * **App Developers**
    - Can create instances and storage buckets in the `hub_compute_and_storage_compartment` compartment.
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
  - Run cost reports for the `hub_network_compartment` compartment to analyze **data transfer expenses** clearly.

---

# How to create VCN

- **Step 1:** Click the Navigation Menu , go to Networking, and select Virtual Cloud Networks.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/84709b63-9a7d-4912-9569-8dbc97a4ecff" />

- **Step 2:** Click Action > Start VCN Wizard button.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dafa69ed-9457-4afd-8045-b45ff74a72ba" />

- **Step 3:** Select Create VCN with Internet Connectivity and click Start VCN Wizard. (This is the best option because it sets up your internet access and firewalls automatically).
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/642a5b3c-93d5-4794-b3b4-5c7af2577441" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/806a1db2-a478-4301-a747-7af92e2f6184" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/371083b4-6099-4326-8a41-5d65a886b927" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/24aa1ecd-4066-44e1-b42d-af58b54f12db" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0af55962-a365-427f-b575-ec10f8b402e6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d7db8468-a7ce-4b9b-8628-2ed0ba6f8a0a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/53255b62-6d94-4e40-bb40-6db6446e3296" />
