# setting up the load balancer

**step 1:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/be0fa0d5-f212-4b20-a358-11fd32a436cd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fefe79e8-330f-4b87-9faf-d4d62bbe9624" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/703ad4f7-4d2f-40d0-8afe-bbef0c568426" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/abbe5737-d6b7-4bc6-a624-a973a4300afe" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/37419d99-13a9-41c0-8901-86d28f0b88d4" />

**step 2:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a7d07d79-0428-48bb-aaeb-a8c0b09a9a5f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1cefca8a-cc09-4736-b5b3-f321aedad5e0" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4c94c35d-3cb3-4e7c-8209-1829baef5a1c" />

We can run the exact same application and services across multiple different app servers, and add them all here as backups.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5b7a498a-a6e3-49f0-b4a1-5b43236326c9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/72f6aa0b-66cf-4bf8-bdbc-3ecddd4fc2e6" />


**step 3:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3c008c03-a238-4c30-9b4e-4989569bdd08" />

The OCI Load Balancer is a separate, fully managed PaaS service where the Listener sits at the front to capture incoming internet traffic. We must specify a particular port for the Listener to use; this port is completely independent and does not depend on the backend server ports. The Listener will simply receive traffic on its designated port and automatically transfer it to the specific port configured for the backend app servers.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c0a5b9b1-2110-48a0-9b53-3092bd42e410" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3c1c6fb5-f655-4a5e-a725-412476fe32d8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c48904a5-3654-4e0a-b6d3-369ecd6a5e52" />




# setting up the hub

**step 1:-**

# Centralized NAT Gateway Traffic Flow

In the Hub VCN, we need a **NAT Gateway** to provide Internet connectivity for private workloads in the Spoke VCN. The Hub VCN also has an **Internet Gateway (IGW)** for its own public Internet access.

We don't need a **NAT Gateway route in the Hub public subnet route table** because the Hub public subnet uses the Internet Gateway for Internet access. The NAT Gateway is used for private Spoke workloads, not for the Hub public subnet.

When a Spoke private subnet has `0.0.0.0/0 → DRG`, the traffic first goes to the **Dynamic Routing Gateway**. It does **not** directly go to the Hub public subnet. The DRG routing then sends the traffic toward the Hub's centralized NAT path.

The NAT Gateway performs **source NAT (SNAT)**, replacing the private source IP with its public IP. The translated traffic then reaches the Internet through the **Internet Gateway**. The return traffic comes back through the Internet Gateway to the NAT Gateway, which translates it back and sends it toward the Spoke through the DRG.

```text
Spoke Private Subnet
        |
        | 0.0.0.0/0 → DRG
        v
       DRG
        |
        | DRG routing
        v
   Hub NAT Gateway
        |
        | SNAT
        v
  Internet Gateway
        |
        v
     INTERNET









