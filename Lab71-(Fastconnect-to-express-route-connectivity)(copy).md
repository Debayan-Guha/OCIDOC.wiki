## 🧾 Lab values used

| Item | Value |
|---|---|
| Azure Resource Group | Hub_Network |
| Azure Region | East US |
| Azure VNet | Azure_Hub_Network – 172.16.0.0/16 |
| Azure Subnets | Azure_Subnet – 172.16.0.0/24, GatewaySubnet – 172.16.1.0/24 |
| Virtual Network Gateway | To-OCI-VNG (ExpressRoute, Standard SKU) |
| ExpressRoute Circuit | To-OCI-ExRT (Provider: Oracle Cloud FastConnect, Washington DC, 1 Gbps, Local SKU, Unlimited) |
| Azure VM | To-OCI-VM (Oracle Linux 8.10) |
| OCI Virtual Circuit | To-Azure-FC (Partner: Microsoft Azure: ExpressRoute, Private, 1 Gbps) |
| OCI DRG | Dynamic_Routing_Gateway |



---

# 🟦 Phase 1 ‐ Create ExpressRoute in Azure

## 📁 Step 1: Create the compartment (Resource Group) in Azure

* We need to create a Parent and a Sub-Compartment. In Azure the parent compartment is called a **Subscription** and sub-compartments are called **Resource Groups**.
* Go to **Subscriptions** and open **Azure subscription 1**.

<img width="1892" height="1032" alt="image" src="https://github.com/user-attachments/assets/9be4da12-efbf-495c-a6e6-562b1d4df1f2" />

* From the left menu select **Resource groups** and click **+ Create**.

<img width="1905" height="1021" alt="image" src="https://github.com/user-attachments/assets/5f66ae6a-a073-4484-a1fa-5b7400875a27" />

* Select the subscription, enter the Resource group name **Hub_Network** and choose Region **(US) East US**. Click **Review + create**.

<img width="1902" height="1031" alt="image" src="https://github.com/user-attachments/assets/9a744f98-ea40-4ebd-9911-fceb352b31f8" />

* Review the details and click **Create**.

<img width="1912" height="1027" alt="image" src="https://github.com/user-attachments/assets/10c4350a-0dc9-43b5-adbe-f4d710da9f93" />

* The resource group **Hub_Network** is now listed.

<img width="1905" height="1031" alt="image" src="https://github.com/user-attachments/assets/5671bfd3-2a5a-4ea2-b775-eb60a921783e" />

## 🌐 Step 2: Create the VNet (Network) in Azure

The VNet is the Azure equivalent of an OCI VCN.

* Search for **Virtual networks** and click **+ Create**.

<img width="1911" height="1027" alt="image" src="https://github.com/user-attachments/assets/f44a41d5-c5eb-4e15-8e31-d7256d5e7019" />

* **Basics** tab: Subscription **Azure subscription 1**, Resource group **Hub_Network**, Virtual network name **Azure_Hub_Network**, Region **(US) East US**.

<img width="1912" height="1031" alt="image" src="https://github.com/user-attachments/assets/fccd7b9b-b033-4f48-9085-a96009456741" />

* **Address space** tab: keep the address space **172.16.0.0/16** and the default subnet, renamed to **Azure_Subnet** (**172.16.0.0/24**). This subnet will host our workloads (VM).

<img width="1901" height="1027" alt="image" src="https://github.com/user-attachments/assets/4e206168-fc30-4c6e-9e79-f57af2e1dd49" />

## 🧱 Step 3: Create the Gateway Subnet

Create one more subnet which will be dedicated to gateways. It is used by the **Virtual Network Gateway** and must be named exactly **GatewaySubnet**.

* Click **+ Add a subnet**, set Subnet purpose to **Virtual Network Gateway** (the name is auto-filled as **GatewaySubnet**), Starting address **172.16.1.0**, Size **/24**, then click **Add**.

<img width="1911" height="1022" alt="image" src="https://github.com/user-attachments/assets/1dbc6cc1-baba-491b-86da-a3bcc818bfbc" />

* Both subnets are now visible: **Azure_Subnet (172.16.0.0/24)** and **GatewaySubnet (172.16.1.0/24)**.

<img width="1912" height="1027" alt="image" src="https://github.com/user-attachments/assets/2003525f-5a9f-461c-89a2-fbee1905c45c" />

* On **Review + create**, confirm "Validation passed" and click **Create**.

<img width="1907" height="1025" alt="image" src="https://github.com/user-attachments/assets/36add094-9aa0-40ae-812d-9f12763f528b" />

* The deployment completes successfully.

<img width="1906" height="1036" alt="image" src="https://github.com/user-attachments/assets/55f8b3ca-6af3-4127-a2c7-a0bd68deac86" />

* The VNet **Azure_Hub_Network** is now listed.

<img width="1907" height="1030" alt="image" src="https://github.com/user-attachments/assets/02d3839a-8e7a-4094-b9fb-006d5cc94b9c" />

## 🚪 Step 4: Create the Virtual Network Gateway (similar to DRG in OCI)

Now let's create a gateway, similar to the **DRG in OCI**, which will use the separate GatewaySubnet created above.

* First verify the subnets: open **Azure_Hub_Network ➜ Settings ➜ Subnets**.

<img width="1912" height="1035" alt="image" src="https://github.com/user-attachments/assets/6fb04fe1-9aeb-4705-a0b9-79357cae6c1c" />

* Confirm that **Azure_Subnet** and **GatewaySubnet** exist.

<img width="1197" height="965" alt="image" src="https://github.com/user-attachments/assets/d8e3dfef-6283-4561-a7dd-843bf59cebfb" />

> 📝 **Note:** In OCI it's **FastConnect** and in Azure it's **ExpressRoute**. The Virtual Network Gateway (type ExpressRoute) is what connects the VNet to the ExpressRoute circuit – just like a DRG connects a VCN to FastConnect.

* Go to **Hybrid connectivity ➜ ExpressRoute gateways** and click **+ Create**.

<img width="1905" height="1036" alt="image" src="https://github.com/user-attachments/assets/54f37609-a45e-4d30-8065-181404538967" />

* Fill in the details:
  * Name: **To-OCI-VNG**
  * Region: **East US**
  * Gateway type: **ExpressRoute**
  * SKU: **Standard**
  * Virtual network: **Azure_Hub_Network** (the subnet **GatewaySubnet 172.16.1.0/24** is selected automatically)

<img width="1907" height="1027" alt="image" src="https://github.com/user-attachments/assets/4c8a2cb2-9a8d-42e5-a239-fcd4fcc6a3fc" />

* Review and click **Create**.

<img width="1912" height="1032" alt="image" src="https://github.com/user-attachments/assets/ae1ef29f-f2d1-4ed6-a751-27c57ad27f10" />

> ⏳ Gateway creation can take **30–45 minutes**.

* The Virtual Network Gateway **To-OCI-VNG** is created.

<img width="1907" height="1037" alt="image" src="https://github.com/user-attachments/assets/cdb2a7a7-1a33-4d87-9cbf-abf56dd9bb4f" />

## 🔌 Step 5: Create the ExpressRoute Circuit (similar to FastConnect in OCI)

Let's create the ExpressRoute circuit, which is similar to FastConnect in OCI.

* Go to **Hybrid connectivity ➜ ExpressRoute circuits** and click **+ Create**.

<img width="1907" height="1027" alt="image" src="https://github.com/user-attachments/assets/6d820039-7ad4-45b4-a382-936e74aac599" />

* **Configuration** tab: Subscription **Azure subscription 1**, Resource group **Hub_Network**, Port type **Provider**.

<img width="1912" height="962" alt="image" src="https://github.com/user-attachments/assets/679f1414-32c8-4e41-ad96-860efc6286a9" />

* Circuit details:
  * Use existing circuit or create new: **Create new**
  * Region: **East US**
  * Circuit name: **To-OCI-ExRT**
  * Port type: **Provider**
  * Peering location: **Washington DC**
  * Provider: **Oracle Cloud FastConnect**

<img width="1902" height="967" alt="image" src="https://github.com/user-attachments/assets/b3055e78-8534-452f-8a2e-daa348b51020" />

* Bandwidth **1 Gbps**, SKU **Local**, Billing model **Unlimited**. Click **Review + create**.

<img width="1907" height="1012" alt="image" src="https://github.com/user-attachments/assets/353e47b3-1f5c-4cb6-843f-47a05491500d" />

> 💡 **Tip:** The **Local** SKU works here because Azure East US and OCI Ashburn are in the same metro (Washington DC) and it includes unlimited data transfer.

* Review the configuration (Resiliency: Standard) and click **Create**.

<img width="1891" height="877" alt="image" src="https://github.com/user-attachments/assets/a99feecc-4d6c-499d-b564-4444111b791f" />

## 🖥️ Step 6: Create a test instance (VM) in Azure

Let's create a virtual machine now. It will be used to test the connectivity to OCI.

* Go to **Virtual machines** and click **+ Create ➜ Virtual machine**.

<img width="1907" height="1031" alt="image" src="https://github.com/user-attachments/assets/6e1795b8-7efe-4b1a-86d8-ed1460aa9db5" />

* **Basics** tab: Resource group **Hub_Network**, VM name **To-OCI-VM**, Region **(US) East US**, Availability zone, Security type **Trusted launch virtual machines**.

<img width="1907" height="1035" alt="image" src="https://github.com/user-attachments/assets/b1319a5f-7c78-4306-b9cd-4b9d64289a2b" />

* Authentication type **Password**, Username **azureuser**, and allow inbound ports **HTTP (80), HTTPS (443), SSH (22)**.

<img width="1907" height="1027" alt="image" src="https://github.com/user-attachments/assets/25cf855e-f066-40b6-8204-2b4faf4855f3" />

* **Disks** tab: OS disk type **Standard SSD**.

<img width="1912" height="1027" alt="image" src="https://github.com/user-attachments/assets/7f385c59-3701-4509-8b4e-7d404dc4d35d" />

* **Networking** tab: select the virtual network and subnet, and create a public IP (**To-OCI-VM-ip**).

<img width="1912" height="977" alt="image" src="https://github.com/user-attachments/assets/309bf932-90b4-4a92-a67e-1beb16839935" />

> 📝 **Note:** For the VM to use the ExpressRoute path, make sure it is placed in **Azure_Hub_Network / Azure_Subnet** (the VNet connected to the gateway). A VM in a different VNet will need VNet peering (with gateway transit) to reach OCI.

* Keep public inbound ports as selected and Load balancing as **None**.

<img width="1907" height="1036" alt="image" src="https://github.com/user-attachments/assets/8d7e0fe1-d1a5-4bef-aa8b-ad54d083098b" />

* **Management** tab: keep the defaults.

<img width="1905" height="1031" alt="image" src="https://github.com/user-attachments/assets/c78e6193-8261-493c-becc-8af6218b30e4" />

* **Monitoring** tab: Boot diagnostics **Enable with managed storage account (recommended)**.

<img width="1915" height="1032" alt="image" src="https://github.com/user-attachments/assets/9a23726c-9c46-407b-be6a-9764a866e3cd" />

* **Review + create**: verify the details (Image **Oracle Linux 8.10**, Size **Standard D2nlds v6**) and click **Create**.

<img width="1902" height="1026" alt="image" src="https://github.com/user-attachments/assets/b5f7a2cf-5744-4eb5-b745-83f0ef058d21" />

* The VM **To-OCI-VM** is **Running**. Note its public and private IP address.

<img width="1911" height="1030" alt="image" src="https://github.com/user-attachments/assets/8cc356ed-9d62-48f4-bb02-cc1641403327" />

* To log in, click **Connect**.

<img width="1915" height="1036" alt="image" src="https://github.com/user-attachments/assets/aea2d2eb-834c-4aa1-82ac-5fb2dea1e52a" />

* The Connect page shows the SSH command and confirms port 22 is accessible.

<img width="1907" height="1035" alt="image" src="https://github.com/user-attachments/assets/b6c3ad07-0dc4-4884-962b-a9ce2e413c2d" />

* Under **SSH using Azure CLI**, click **Connect** (Connect using Cloud Shell).

<img width="1911" height="1047" alt="image" src="https://github.com/user-attachments/assets/e90213fa-73e5-4c6c-a0a0-5ba1684441c7" />

* Choose **Bash** in Azure Cloud Shell.

<img width="1482" height="340" alt="image" src="https://github.com/user-attachments/assets/efe6ba57-d0f0-4edc-a13b-8707fc1f082f" />

* We are logged in to the VM through **az ssh vm**.

<img width="1912" height="1027" alt="image" src="https://github.com/user-attachments/assets/b8c0cd72-117b-4e4a-a581-07fa04887362" />

* Open the ExpressRoute circuit **To-OCI-ExRT**. At this stage the **Provider status is NotProvisioned** because the OCI side is not configured yet. Copy the **Service key** – we need it in OCI.

<img width="1906" height="1025" alt="image" src="https://github.com/user-attachments/assets/537a5172-79cf-4160-9481-922e7015d370" />

---

# 🟥 Phase 2 ‐ Create FastConnect in OCI

## ⚡ Step 7: Create the FastConnect connection

* In the OCI Console (region **US East (Ashburn)**) go to **Networking ➜ Customer connectivity ➜ FastConnect**.

<img width="1917" height="882" alt="image" src="https://github.com/user-attachments/assets/1b4fba3a-11db-4b17-af28-ccb4e5b550d9" />

* Select the compartment **Hub_Network_Compartment** and click **Create FastConnect**.

<img width="1917" height="1002" alt="image" src="https://github.com/user-attachments/assets/7c395663-91cf-409f-b9dc-b8beff2c57b0" />

* Connection type: **FastConnect partner**. Redundancy level: **Single virtual circuit**. Click **Next**.

<img width="1917" height="986" alt="image" src="https://github.com/user-attachments/assets/2907e316-c4e4-45b4-859a-d89f81db33a6" />

* Virtual circuit configuration:
  * Name: **To-Azure-FC**
  * Compartment: **Hub_Network_Compartment**
  * Partner: **Microsoft Azure: ExpressRoute**
  * Virtual circuit type: **Private virtual circuit**

<img width="1917" height="836" alt="image" src="https://github.com/user-attachments/assets/9e362010-7a1a-4635-a768-50d8b4385f2c" />

## 🔑 Step 8: Add the Partner Service Key

Below is our **Partner Service Key**, which we get from the Azure ExpressRoute circuit (Overview ➜ **Service key**).

<img width="1912" height="1030" alt="image" src="https://github.com/user-attachments/assets/0a07a320-e206-418b-bf3d-fe89ac066c52" />

* Traffic: **All traffic**. Select the DRG compartment **Hub_Network_Compartment** and DRG **Dynamic_Routing_Gateway**, Provisioned bandwidth **1 Gbps**, and paste the **Partner service key**.

<img width="1905" height="540" alt="image" src="https://github.com/user-attachments/assets/9c3661d4-4817-4e6b-a2d7-dc2fc8be9a84" />

* Enter the **BGP IP addresses** (two /30 subnets, one for primary and one for secondary) and keep MTU **1500**:
  * Customer primary BGP IPv4: **10.255.255.2/30**
  * Oracle primary BGP IPv4: **10.255.255.1/30**
  * Customer secondary BGP IPv4: **10.255.255.6/30**
  * Oracle secondary BGP IPv4: **10.255.255.5/30**

<img width="1902" height="761" alt="image" src="https://github.com/user-attachments/assets/6c5d3090-435e-4f2f-a31c-322af22a680c" />

* Review all the details and click **Create**.

<img width="1910" height="991" alt="image" src="https://github.com/user-attachments/assets/f420fa23-5f8d-4eab-a7b4-36184c3b0c35" />

* The virtual circuit **To-Azure-FC** is provisioned (100% – Completed).

<img width="1916" height="985" alt="image" src="https://github.com/user-attachments/assets/d2f0614b-2818-4205-af24-8cabda83e3b8" />

* The virtual circuit shows **Provisioning** state while Oracle and Microsoft complete the setup.

<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/603cf551-016d-4dfe-aafd-bcac6b849425" />

## 📡 Step 9: Understand BGP

**BGP (Border Gateway Protocol)** is the dynamic routing protocol used between OCI and Azure over this link. Instead of adding static routes, each side **advertises its own network prefixes** to the other side through the BGP session, so Azure learns the OCI VCN CIDR and OCI learns the Azure VNet CIDR (172.16.0.0/16) automatically.

* **ASN (Autonomous System Number)** identifies each side of the session. Here the **Customer BGP ASN is 12076 (Microsoft)** and the **Oracle BGP ASN is 31898**.
* **Two BGP sessions (Primary and Secondary)** are created for redundancy, each on its own **/30 subnet**:
  * Primary: 10.255.255.0/30 ➜ Oracle **.1**, Azure **.2**
  * Secondary: 10.255.255.4/30 ➜ Oracle **.5**, Azure **.6**
* These addresses are only for the BGP peering (they must not overlap with your VCN or VNet ranges).
* When the session is established, the **IPv4 BGP state** changes from **Down** to **Up**.

### 📡 BGP peering diagram

```mermaid
flowchart LR
    subgraph MS["☁️ Microsoft Edge - ASN 12076"]
        M1["MSEE Primary<br/>10.255.255.2/30"]
        M2["MSEE Secondary<br/>10.255.255.6/30"]
    end
    subgraph OR["🔴 Oracle Edge - ASN 31898"]
        O1["Oracle Primary<br/>10.255.255.1/30"]
        O2["Oracle Secondary<br/>10.255.255.5/30"]
    end
    M1 <-->|"🟢 BGP session 1"| O1
    M2 <-->|"🟢 BGP session 2"| O2
```

### 🔄 How routes are exchanged

```mermaid
sequenceDiagram
    participant AZ as ☁️ Azure (VNet Gateway)
    participant MS as 🔌 Microsoft Edge (ASN 12076)
    participant OR as ⚡ Oracle Edge (ASN 31898)
    participant DRG as 🔀 OCI DRG
    MS->>OR: BGP OPEN (peering on 10.255.255.0/30)
    OR->>MS: BGP OPEN / KEEPALIVE
    Note over MS,OR: 🟢 Session Established (BGP state: Up)
    AZ->>MS: VNet prefix 172.16.0.0/16
    MS->>OR: Advertise 172.16.0.0/16
    OR->>DRG: Install route to Azure
    DRG->>OR: VCN prefix (OCI CIDR)
    OR->>MS: Advertise OCI CIDR
    MS->>AZ: Install route to OCI
```

<img width="1917" height="1026" alt="image" src="https://github.com/user-attachments/assets/11e5b5d9-a0c2-4160-a554-e282188cd3d0" />

* The **Dynamic routing gateway attachment** tab shows the virtual circuit attached to **Dynamic_Routing_Gateway**.

<img width="1917" height="937" alt="image" src="https://github.com/user-attachments/assets/c1166238-7771-42b7-abc8-c6feee17a4c0" />

---

# 🟩 Phase 3 ‐ Connect the Azure VNet Gateway to the ExpressRoute Circuit

## 🔗 Step 10: Create the ExpressRoute connection in Azure

As in OCI, where the connection is configured in FastConnect, in Azure we now create a **connection** between the ExpressRoute circuit and the Virtual Network Gateway.

* Open **To-OCI-ExRT ➜ Settings ➜ Connections** and click **+ Add**.

<img width="1916" height="1037" alt="image" src="https://github.com/user-attachments/assets/70092f7e-7959-468a-b34f-ec1ac1a70189" />

* **Basics** tab: Resource group **Hub_Network**, Connection type **ExpressRoute**.

<img width="1902" height="1025" alt="image" src="https://github.com/user-attachments/assets/e1d5b7d4-92af-4599-a3ea-d6fcabc68365" />

* **Settings** tab: Resiliency **Standard Resiliency**.

<img width="1482" height="587" alt="image" src="https://github.com/user-attachments/assets/8ee49246-024e-4aad-9895-bb2036048d8d" />

* Virtual network gateway **To-OCI-VNG**, Name **To-OCI-Connection-Request-1**, ExpressRoute circuit **To-OCI-ExRT**, Routing weight **0**.

<img width="1917" height="517" alt="image" src="https://github.com/user-attachments/assets/f67f0ff5-2ccc-4645-83af-1473e684890a" />

* **Monitoring** tab: keep the defaults.

<img width="1906" height="1027" alt="image" src="https://github.com/user-attachments/assets/62a04eec-4282-4bd5-80b0-2e76b1b86953" />

* **Review + create**: confirm "Validation passed" and click **Create**.

<img width="1897" height="1032" alt="image" src="https://github.com/user-attachments/assets/189c5b7f-7378-4f69-b46a-c445709bd70b" />

## 🔍 Step 11: Verify the connectivity

### 🔄 Provisioning status flow

```mermaid
sequenceDiagram
    actor U as 👩‍💻 Admin
    participant AZ as ☁️ Azure ExpressRoute
    participant OCI as ⚡ OCI FastConnect
    U->>AZ: Create circuit To-OCI-ExRT
    AZ-->>U: 🔑 Service key (Provider status: NotProvisioned)
    U->>OCI: Create virtual circuit + paste service key
    OCI->>AZ: Provision circuit with Microsoft
    AZ-->>OCI: ✅ Provider status: Provisioned
    OCI-->>U: Lifecycle: Provisioned, BGP: Up
    U->>AZ: Create connection (Circuit ↔ To-OCI-VNG)
    AZ-->>U: ✅ Connection Succeeded
```

* We can see the Azure ExpressRoute connection has been created with status **Succeeded**.

<img width="1910" height="1032" alt="image" src="https://github.com/user-attachments/assets/f9d44920-9bc5-4d70-9c2d-3a5cbc5d510b" />

* On the ExpressRoute circuit Overview, the **Provider status** is now **Provisioned**.

<img width="1912" height="1037" alt="image" src="https://github.com/user-attachments/assets/a3e30c4c-c890-4e0f-939c-38e7756eaf4a" />

* In OCI, the FastConnect virtual circuit **To-Azure-FC** is **Provisioned** and the **IPv4 BGP state is Up**. The private connection between Azure and OCI is established. ✅

<img width="1915" height="982" alt="image" src="https://github.com/user-attachments/assets/743eba67-6f8e-44d5-96fb-f9f9438effed" />

---

## 📊 Summary

| Side | Resource | Status |
|---|---|---|
| ☁️ Azure | ExpressRoute circuit To-OCI-ExRT | 🟢 Provider status: Provisioned |
| ☁️ Azure | Connection To-OCI-Connection-Request-1 | 🟢 Succeeded |
| 🔴 OCI | FastConnect virtual circuit To-Azure-FC | 🟢 Provisioned, IPv4 BGP: Up |

## 🏓 Step 12: Test end-to-end connectivity

1. 🔴 **OCI – VCN route table:** add a rule **Destination 172.16.0.0/16 ➜ Target: Dynamic Routing Gateway**.
2. 🔴 **OCI – Security List / NSG:** add an ingress rule for source **172.16.0.0/16** (ICMP for ping, TCP 22 for SSH).
3. ☁️ **Azure – NSG:** allow inbound from the **OCI VCN CIDR**.
4. ☁️ **Azure – Effective routes:** on the VM's network interface open **Help ➜ Effective routes** and check that the OCI CIDR is learned with next hop type **Virtual network gateway**.
5. 🖥️ From **To-OCI-VM**, test against the OCI instance's **private IP**:

```bash
ping <OCI-instance-private-IP>
ssh opc@<OCI-instance-private-IP>
traceroute <OCI-instance-private-IP>
```

<p><img width="1340" height="1032" alt="image" src="https://github.com/user-attachments/assets/8edb78c5-7e96-4174-81d8-fef030358e4c" /></p>

<p><img width="746" height="996" alt="image" src="https://github.com/user-attachments/assets/f817dadc-faf5-4c1f-93b1-dc98496f4a79" /></p>

<p><img width="691" height="582" alt="image" src="https://github.com/user-attachments/assets/00570f81-5fce-412a-8e55-610a1cfa4e4a" /></p>

<p><img width="1337" height="807" alt="image" src="https://github.com/user-attachments/assets/27c51473-c940-48f7-8060-a98c30fc8244" /></p>

<p><img width="1332" height="812" alt="image" src="https://github.com/user-attachments/assets/40fb2921-a7f3-486d-9f90-fdbb11b77719" /></p>

<p><img width="1335" height="857" alt="image" src="https://github.com/user-attachments/assets/4713caa6-c2a0-4d09-be2e-0d5322a4a4b8" /></p>

now pinging from OCI to Azure

<img width="1156" height="547" alt="image" src="https://github.com/user-attachments/assets/4bac59fd-a5dd-4d06-b28d-fd65a01aa797" />

now pinging from Azure to OCI

<img width="935" height="627" alt="image" src="https://github.com/user-attachments/assets/ca37f91f-aab7-4694-a374-ffd9317a8ceb" />

> 💡 A low, steady latency (typically a few ms between Azure East US and OCI Ashburn) confirms traffic is using the private link and not the internet.

## 🛠️ Troubleshooting

```mermaid
flowchart TD
    Q1{"Azure Provider status<br/>= Provisioned?"} -->|No| F1["🔑 Check the service key in OCI<br/>and the peering location / provider"]
    Q1 -->|Yes| Q2{"OCI IPv4 BGP state<br/>= Up?"}
    Q2 -->|No| F2["📡 Check BGP /30 addresses<br/>match on both sides"]
    Q2 -->|Yes| Q3{"Azure connection<br/>= Succeeded?"}
    Q3 -->|No| F3["🔗 Create the connection<br/>Circuit ↔ To-OCI-VNG"]
    Q3 -->|Yes| Q4{"Ping works?"}
    Q4 -->|No| F4["🛡️ Check VCN route table → DRG,<br/>Security List / NSG,<br/>Azure NSG, VM in the right VNet"]
    Q4 -->|Yes| OK(["🎉 Connectivity working"])
```

| ❌ Problem | 🔎 Likely cause | ✅ Fix |
|---|---|---|
| Provider status stays **NotProvisioned** | OCI virtual circuit not created or wrong service key | Re-check the key in OCI FastConnect |
| BGP state **Down** | BGP IPs mismatch / provisioning still in progress | Verify the /30 addresses, wait a few minutes |
| IPv6 BGP **Down** / IPv6 redundancy "SLA not met" | IPv6 not configured in this lab | Expected – can be ignored for IPv4-only |
| Ping fails, BGP Up | Missing route rule or security rule | Add route to DRG + Security List / NSG rules |
| VM can't reach OCI | VM is in a different VNet | Place VM in Azure_Hub_Network or peer the VNets with gateway transit |
| Overlapping IPs | Same CIDR used in Azure and OCI | Re-plan non-overlapping CIDRs |

## 🆚 Extra: FastConnect / ExpressRoute vs Site-to-Site VPN

| Feature | ⚡ FastConnect + ExpressRoute | 🔐 Site-to-Site VPN (IPSec) |
|---|---|---|
| Path | Private, dedicated link | Over the public internet (encrypted) |
| Latency | Low and predictable | Variable |
| Bandwidth | 1 Gbps – 10 Gbps+ | Limited by tunnel / internet |
| Setup | Service key + BGP | IKE / IPSec + BGP or static routes |
| Best for | Production, migration, Oracle DB ↔ Azure apps | Dev/test, backup path, small workloads |
| Cost | Higher (circuit + gateway) | Lower |

> 💡 A common design is **FastConnect/ExpressRoute as primary** and **Site-to-Site VPN as backup**.

## 🚚 Extra: How this link is used in an Azure ➜ OCI migration

```mermaid
flowchart LR
    A["☁️ Azure workloads<br/>VMs / SQL / Apps"] -->|"🔗 Private link<br/>ExpressRoute ⇄ FastConnect"| B["🔴 OCI<br/>Compute / Oracle DB / ADB"]
    A -.->|"1️⃣ Data replication<br/>(Data Guard, GoldenGate, rsync)"| B
    A -.->|"2️⃣ Hybrid phase<br/>App in Azure, DB in OCI"| B
    A -.->|"3️⃣ Cutover<br/>Move apps to OCI"| B
```

* 📦 **Data transfer:** move large databases and files privately with high throughput.
* 🔄 **Hybrid / multicloud phase:** keep the application in Azure while the Oracle Database runs in OCI, with low latency between them.
* ✂️ **Cutover:** after testing, move the remaining workloads to OCI with minimal downtime.

## 🔒 Extra: Best practices

* 🧮 Plan **non-overlapping CIDRs** for Azure VNets and OCI VCNs before building.
* 📍 Keep both sides in the **same metro** (e.g., East US ↔ Ashburn) for the lowest latency.
* 🔁 Use **redundant** circuits / BGP sessions for production workloads.
* 🛡️ Restrict Security Lists / NSGs to the specific CIDRs and ports you need.
* 📈 Enable **monitoring** (Azure Connection Monitor, OCI FastConnect metrics) to track BGP state and throughput.
* 🏷️ Use clear names and tags (To-OCI-…, To-Azure-…) so both teams can identify the link.

## 💰 Cost tip

> ⚠️ ExpressRoute and the Virtual Network Gateway are billed as soon as they are created. 🧹 Delete the connection, circuit and gateway (and the OCI virtual circuit) after the lab if you don't need them.

**Clean-up order:** 🔗 Azure connection ➜ ⚡ OCI virtual circuit ➜ 🔌 ExpressRoute circuit ➜ 🚪 Virtual Network Gateway ➜ 🖥️ VM ➜ 📁 Resource group.

## 🎤 Interview Questions & Answers

> 💡 Click a question to expand the answer.

### 🟢 Basics

<details>
<summary><b>Q1. What is OCI FastConnect?</b></summary>

A dedicated, private network connection between your on-premises network (or another cloud) and OCI. Traffic does not go over the public internet, so latency is lower and more consistent. It connects to a VCN through a **DRG**.

</details>

<details>
<summary><b>Q2. What is Azure ExpressRoute?</b></summary>

The Azure equivalent of FastConnect: a private connection to Microsoft Azure through a connectivity provider or a direct port. It connects to a VNet through a **Virtual Network Gateway** of type ExpressRoute.

</details>

<details>
<summary><b>Q3. What is the Oracle Interconnect for Azure?</b></summary>

A partnership between Oracle and Microsoft that directly links FastConnect and ExpressRoute in selected metro locations (e.g., Ashburn ↔ Washington DC). No third-party provider or physical cross-connect is needed – you just exchange a **service key**.

</details>

<details>
<summary><b>Q4. What is the role of the Service Key?</b></summary>

Azure generates the service key when the ExpressRoute circuit is created. You paste it into the OCI FastConnect virtual circuit (Partner service key). It tells Oracle and Microsoft which circuit to link, and Azure provider status then changes from **NotProvisioned** to **Provisioned**.

</details>

<details>
<summary><b>Q5. Which side do you configure first – Azure or OCI? Why?</b></summary>

**Azure first.** The ExpressRoute circuit must exist to get the service key, which OCI needs to create the FastConnect partner virtual circuit.

</details>

<details>
<summary><b>Q6. What is the OCI equivalent of an Azure Virtual Network Gateway?</b></summary>

The **Dynamic Routing Gateway (DRG)**. Both act as the virtual router that connects the private network (VNet / VCN) to private connectivity such as ExpressRoute / FastConnect or VPN.

</details>

<details>
<summary><b>Q7. Why do we need a GatewaySubnet in Azure?</b></summary>

The Virtual Network Gateway is deployed into a dedicated subnet that **must be named exactly GatewaySubnet**. No other resources (VMs etc.) should be placed in it. In this lab it is 172.16.1.0/24.

</details>

### 🟡 BGP & Routing

<details>
<summary><b>Q8. What is BGP and why is it used here?</b></summary>

**Border Gateway Protocol** is a dynamic routing protocol. Over the interconnect, Azure and OCI exchange routes with BGP so each side learns the other's CIDR automatically – no static routes needed – and it supports failover between primary and secondary sessions.

</details>

<details>
<summary><b>Q9. What are the BGP ASNs in an Azure ↔ OCI interconnect?</b></summary>

Microsoft uses **ASN 12076** (shown as Customer BGP ASN in OCI) and Oracle uses **ASN 31898**.

</details>

<details>
<summary><b>Q10. Why are two /30 subnets used for BGP?</b></summary>

One /30 for the **primary** and one for the **secondary** BGP session, for redundancy. In a /30 there are two usable IPs: one for Oracle and one for Microsoft (e.g., 10.255.255.1 Oracle / .2 Azure, and .5 Oracle / .6 Azure).

</details>

<details>
<summary><b>Q11. What is the difference between a Private and a Public virtual circuit in FastConnect?</b></summary>

**Private** advertises private (RFC 1918) addresses and connects to a VCN through a DRG – used for Azure ↔ OCI VNet/VCN traffic. **Public** gives access to OCI public services (e.g., Object Storage) over FastConnect using public IP prefixes.

</details>

### 🟠 Configuration & Cost

<details>
<summary><b>Q12. What are the ExpressRoute SKUs and which one did we use?</b></summary>

**Local** – access only to Azure regions in or near the peering location, unlimited data included. **Standard** – regions in the same geopolitical area. **Premium** – global access. We used **Local** because East US is close to the Washington DC peering location.

</details>

<details>
<summary><b>Q13. What do Metered vs Unlimited billing mean in ExpressRoute?</b></summary>

**Metered** – you pay a lower port fee plus a charge per GB of outbound data. **Unlimited** – a higher fixed fee with all data transfer included. The Local SKU only supports Unlimited.

</details>

<details>
<summary><b>Q14. What resources are billed in this lab and how do you clean up?</b></summary>

The **ExpressRoute circuit**, **Virtual Network Gateway**, VM and public IP in Azure, and the FastConnect port hours in OCI. Delete in order: Azure connection ➜ OCI virtual circuit ➜ ExpressRoute circuit ➜ gateway ➜ VM ➜ resource group.

</details>

<details>
<summary><b>Q15. How long does it take to create the Azure Virtual Network Gateway?</b></summary>

Typically **30–45 minutes**, so it is usually created early in the lab while you configure other resources.

</details>

### 🔴 Troubleshooting & Scenarios

<details>
<summary><b>Q16. The BGP state is Up but the Azure VM cannot ping the OCI instance. What do you check?</b></summary>

1) OCI VCN **route table** has the Azure CIDR ➜ DRG. 2) OCI **Security List / NSG** allows ICMP/SSH from the Azure CIDR. 3) Azure **NSG** allows the OCI CIDR. 4) The VM is in the VNet connected to the gateway (or peered with gateway transit). 5) The OS firewall on the instance (e.g., firewalld) is not blocking traffic. 6) Azure **Effective routes** show the OCI prefix.

</details>

<details>
<summary><b>Q17. Azure Provider status stays NotProvisioned. What could be wrong?</b></summary>

The OCI virtual circuit has not been created yet, the **service key** is wrong, or the circuit uses the wrong provider / peering location. Check that the provider is **Oracle Cloud FastConnect** and the key matches.

</details>

<details>
<summary><b>Q18. Why must CIDR ranges not overlap between Azure and OCI?</b></summary>

BGP would advertise identical prefixes on both sides, so routers can't decide where to send traffic. Routes may be rejected or traffic goes to the wrong network. Plan unique ranges (e.g., Azure 172.16.0.0/16, OCI 10.0.0.0/16).

</details>

<details>
<summary><b>Q19. FastConnect/ExpressRoute vs Site-to-Site VPN – when would you use each?</b></summary>

Use the **private interconnect** for production, migrations and latency-sensitive traffic (e.g., Azure apps talking to Oracle DB in OCI). Use **IPSec VPN** for dev/test, low cost, or as a **backup path** to the private link.

</details>

<details>
<summary><b>Q20. Is traffic over FastConnect/ExpressRoute encrypted?</b></summary>

Not by default – it is private but not encrypted. If encryption is required, run **IPSec over FastConnect** (OCI option "IPSec over FastConnect traffic only") or use application-level encryption (TLS).

</details>

<details>
<summary><b>Q21. How does this interconnect help an Azure ➜ OCI migration?</b></summary>

It provides a fast, private path to replicate data (Data Guard, GoldenGate, RMAN, rsync), allows a **hybrid phase** where apps stay in Azure while the database runs in OCI, and enables a smooth **cutover** with minimal downtime.

</details>

<details>
<summary><b>Q22. How do you make this design highly available?</b></summary>

Use the redundant BGP sessions (primary + secondary), consider **redundant virtual circuits** / Maximum Resiliency in Azure, a zone-redundant gateway SKU, and a **Site-to-Site VPN as backup**. Monitor BGP state with OCI metrics and Azure Connection Monitor.

</details>

















