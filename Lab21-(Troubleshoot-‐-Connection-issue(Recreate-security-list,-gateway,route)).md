
**step 1:** Recreate the Security List.
1. ***Navigate to Security Lists***
   * Open the **OCI Console**.
   * Go to **Networking** > **Virtual Cloud Networks**.
   * Click your specific **VCN**.
   * Click **Security Lists** under the *Resources* menu .
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/99a6eaff-e273-4a91-af1d-20104c6932a6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3d9bf122-ceca-4834-805a-98d046420bd2" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d7c3bb5e-b27a-4bfc-938d-58ac356476b2" />


2. ***Create the Security List***
   * Click **Create Security List**.
   * Enter a clear, descriptive **Name**.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/60cc95ff-c950-4752-a56e-7a998b4390ea" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/20305512-6c56-40dd-9d5d-b8a4b81c4d94" />

3. ***Add Ingress Rules (Incoming Traffic)***
   * **Source Type:** It defines the mechanism or method the firewall uses to identify where incoming traffic originates.
      - **CIDR (Classless Inter-Domain Routing):** Tells the system you will input a standard IP address or a block of IP addresses _(e.g., 0.0.0.0/0 for the whole internet or 192.168.1.1/32 for a single device)_.
      - **Service:** Used exclusively to allow secure traffic originating from official [Oracle Services](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/securityrules.htm) (like OCI Object Storage) via a Service Gateway, completely bypassing the public internet.

   * **Source CIDR:** `0.0.0.0/0` <- means from any address  *(or your specific admin IP)*
   * **Destination Port Range:** It specifies the exact port application traffic must hit on your cloud instance to be allowed through _(eg.`22` *(for Linux SSH)* or `3389` *(for Windows RDP)*)_
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c057c156-bf31-4089-bd04-cacfd14850b5" />

   * Allowing ICMP (Internet Control Message Protocol) via the "All Protocols" selection is important for your server's network health and stability for Error Reporting, Network Diagnostics, Delivery Failures, Network Assistants.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/67ac9944-e47f-41c4-b805-cf0213bb9c05" />


4. ***Add Egress Rules (Outgoing Traffic)***
   * **Destination CIDR:** `0.0.0.0/0`
   * **IP Protocol:** hanging the setting to All Protocols makes the firewall completely dynamic. Server is no longer locked into just one way of talking; it can communicate using any networking language it needs
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/44554849-f9a0-42f3-8f99-e6e71ba4cc1e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/27dce4bb-bf70-4242-8afd-b1c1328ffda1" />


5. ***Attach the Security List to Your Subnet***
   * Go back to your VCN page and click **Subnets**.
   * Click your specific **Subnet**.
   * We can edit the previous security list or add new security list directly.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dfa46f30-5908-41f6-ac93-878d8f8c22f3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d598e4c6-2c98-4952-b055-db3951b0b54c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f8a0a6ea-8c25-4709-9a5e-849e229be994" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b9e363c0-0f1a-4114-ad42-29f259d17c33" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5979d037-d0ea-426a-a5c1-17fc2e9fb886" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d8f9120d-407f-4b46-9eae-cd8962799268" />





**step 2:** Recreate the Internet Gateway (IGW).
   * **Navigate:** Inside your VCN, click Internet Gateways under Resources.
   * **Delete Old:** Locate the broken IGW. Click the three dots. Select Terminate.
   * **Create New:** Click Create Internet Gateway.
   * **Configure:** Enter a name. Select the correct compartment. Click Create.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/19b3710a-b46b-4c76-ae3a-af54e0bd5131" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e8c73a94-3de6-4c87-b390-2be0e0d582fa" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/60e3f774-b618-469f-ab74-0f08053e1613" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/894690f6-0bac-4ba0-a93c-996a05e10a3d" />




**step 3:** Recreate the Route Table
   * **Navigate:** Inside your VCN, click Route Tables under Resources.
   * **Select Table:** Click the Route Table associated with your public subnet.
   * **Remove Broken Route:** Find the old target. Click Remove.
   * **Add New Route Rule:** Click Add Route Rules.
      - **Destination CIDR Block: It specifies the destination network addresses that data packets from your server are trying to reach.
   * **Save:** Click Save Route Rules.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3c3b8fe5-2960-4e7e-aa39-7f6b7a5bc13c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7ab5d9de-e1e5-4de5-8513-c2e097aded31" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/53a5822a-cd59-4c26-89bb-ef502f0ddd5a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0b34f98d-de13-4e2d-8f21-0b700d08adb0" />


      

   





