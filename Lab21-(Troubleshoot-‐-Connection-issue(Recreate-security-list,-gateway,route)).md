# Phase 1: Recreate Clean Components

* **step 1:** Create a New Internet Gateway

   * **Option A: Keep existing gateway (recommended)**
     - No action needed. Proceed to Step 2.

   * **Option B: Delete existing and create new gateway (only if gateway is broken)**

     1. Open the OCI Console menu and navigate to **Networking** > **Virtual Cloud Networks**
     2. Click the name of your **VCN**
     3. Click **Gateways**
     4. Click **Create Internet Gateway** 
     5. Click **Create**

> **Note:** You can only create **one Internet Gateway** per VCN. If you want to create a new one, you must first delete the existing one. If your current gateway is working fine, you can keep it and just recreate the Route Table and Security List.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3792898f-8f5c-4e6e-9c11-424cdd89c30d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f9a60844-b6d0-4727-b024-b9520186de35" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2f3998a3-77cb-4349-a7d8-378fec15137f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/203e821b-7d2b-416f-88a9-09e3ee757c1d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f66ef0e6-f98c-42e2-b207-dc8aa99c3dda" />


---

* **step 2:** Create a New Route Table

  1. Click **Route Tables** on the left menu
  2. Click **Create Route Table**
  4. Click **+ Add Route Rules**
  5. Click **Create Route Table**

> **Note:** This route table will direct internet-bound traffic to the new gateway.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/359ece9d-9d81-4199-9510-aa5527a7dff9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6ebd1692-0878-4674-a59a-c8bce811e5e1" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9d9c04a9-b21b-44e0-8f43-73e1c197d122" />




---

* **step 3:** Create a New Security List

  1. Click **Create Security List**

  2. **Add Ingress Rules** (Incoming Traffic)
     - ***Source Type:*** It defines the mechanism or method the firewall uses to identify where incoming traffic originates.  
       - **CIDR (Classless Inter-Domain Routing):** Tells the system you will input a standard IP address or a block of IP addresses (e.g., 0.0.0.0/0 for the whole internet or 192.168.1.1/32 for a single device).
       - **Service:** Used exclusively to allow secure traffic originating from official [Oracle Services](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/securityrules.htm) (like OCI Object Storage) via a Service Gateway, completely bypassing the public internet.
     - ***Source CIDR:*** 0.0.0.0/0 <- means from any address (or your specific admin IP)

     - ***Destination Port Range:*** It specifies the exact port application traffic must hit on your cloud instance to be allowed through (eg.22 (for Linux SSH) or 3389 (for Windows RDP))
> **Note :** ⚠️ You must add ICMP in Ingress rules. Allowing ICMP (Internet Control Message Protocol) via the "All Protocols" selection is important for your server's network health and stability for Error Reporting, Network Diagnostics, Delivery Failures, Network Assistants.

3. **Add Egress Rules** (Outgoing Traffic)
   - Destination CIDR: 0.0.0.0/0
   - IP Protocol: hanging the setting to All Protocols makes the firewall completely dynamic. Server is no longer locked into just one way of talking; it can communicate using any networking language it needs.


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7b4bb4c3-1acc-489d-82b3-aab8fddd952e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d4560152-dec7-4aa1-9f31-d77bd2f715c2" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9d5ca62d-fab9-4d05-9655-dacf3974c84e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/38f9313c-df59-4190-be18-ebc42c565a1c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/29f497f1-d29a-4a08-9055-90819383542c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/67a1ba52-a11f-44bc-941e-e49f1a2dae49" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a087cc2e-03c1-4bda-9ba1-206dfd0fdcb6" />


---

# Phase 2: Attach to the Subnet

* **step 4:** Swap the Route Table on your Subnet

  1. Click **Subnets** on the left menu
  2. Click your **Subnet** name
  3. Click **Change Route Table** (or click **Edit** at the top of the subnet details page)
  4. Under **Route Table**, select the new table you built in **Step 2**
  5. Click **Save Changes** / **Change Route Table**

> **Note:** The subnet now routes traffic through the new, clean route table.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d3e97055-1ade-4134-b1a5-7deadeffa3f2" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b7f7c752-5de0-4920-87ff-40ae8df7f494" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/96b1cfd9-14bc-4cb9-a915-3d955616a030" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/491b8443-a512-4f1c-8f94-a16297be2739" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6bba080a-9bc1-4d25-a330-c1caa2373f15" />


---

* **step 5:** Swap the Security List on your Subnet

  1. Scroll down the subnet page to the **Security Lists** section
  2. Click **Add Security List**
  3. Select your newly created **Security List** (from Step 3)
  4. Click the **three dots** (⋮) next to the old, broken Security List
  5. Click **Remove** and confirm

> **Note:** The subnet will now immediately route traffic through your clean, newly built configuration.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/93daf5c6-cb31-4d3e-99b1-e92fe9c9446d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/440a8785-7223-44a4-b58f-730c577e49bf" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e7516457-95d2-4ec7-ac8b-5931e00bc9ab" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/74f2c2aa-e928-4318-b25f-4f9c0a36df11" />



---

# Phase 3: Validate Connectivity

1. Connect to an instance in the subnet
2. Test outbound internet:
   ```bash
   ping 8.8.8.8
   curl -I https://google.com


---

# Flow Chart

```
┌─────────────────────────────────────────────────────────────────────┐
│                     PHASE 1: RECREATE COMPONENTS                    │
│                  (Create new ones - keep old ones untouched)        │
└─────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────────────┐
                    │  STEP 1: Internet Gateway   │
                    │  (Keep existing or create)  │
                    └─────────────┬───────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────────┐
                    │  STEP 2: Route Table        │
                    │  (Create NEW with route     │
                    │   0.0.0.0/0 → Gateway)      │
                    └─────────────┬───────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────────┐
                    │  STEP 3: Security List      │
                    │  (Create NEW with ingress   │
                    │   & egress rules)           │
                    └─────────────┬───────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     PHASE 2: ATTACH TO SUBNET                       │
│              (Swap old with new on the subnet)                      │
└─────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────────────┐
                    │  STEP 4: Attach Route Table │
                    │  Subnet → Change Route Table│
                    │  Select NEW Route Table     │
                    └─────────────┬───────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────────┐
                    │  STEP 5: Attach Security    │
                    │  Subnet → Add NEW List      │
                    │  Remove OLD List            │
                    └─────────────┬───────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     PHASE 3: VALIDATE                               │
│                    ping 8.8.8.8 / curl google.com                   │
└─────────────────────────────────────────────────────────────────────┘
```