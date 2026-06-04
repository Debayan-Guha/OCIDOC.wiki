# Objective of this Lab

Design and configure a complete OCI networking environment from scratch and verify both internet connectivity and private communication between two virtual machines.

**Task**
* Create a Virtual Cloud Network (VCN) and Use the existing subnets, route tables, and gateways available within the VCN.
* Create and launch a Production (Prod) VM Instance in the existing Public Subnet.
* Create and configure a new Security List for the Public Subnet used by the Production VM.

* Associate the new Security List with the Public Subnet and remove any unnecessary default Security Lists to ensure only the required security rules are enforced. OCI allows multiple Security Lists to be attached to the same subnet. When this happens, all rules from all attached Security Lists are combined. As a result, an older or default Security List may unintentionally allow traffic that your new Security List is intended to restrict. To maintain clear and predictable security controls, attach the newly created Security List to the subnet and remove any unused default Security Lists, ensuring that only the intended ingress and egress rules are applied.

* Install the Telnet utility on the Production VM.
* Test external connectivity by:
  * Verifying general internet access.
  * Testing connectivity to Google's public IP using Telnet.
* Create and launch a Development (Dev) VM Instance in the existing Private Subnet.
* Create and configure a new Security List for the Private Subnet used by the Development VM.

* Associate the new Security List with the Private Subnet and remove any unnecessary default Security Lists to ensure only the required security rules are enforced. OCI allows multiple Security Lists to be attached to the same subnet. When this happens, all rules from all attached Security Lists are combined. As a result, an older or default Security List may unintentionally allow traffic that your new Security List is intended to restrict. To maintain clear and predictable security controls, attach the newly created Security List to the subnet and remove any unused default Security Lists, ensuring that only the intended ingress and egress rules are applied.

* Configure the required ingress and egress rules in both Security Lists to allow private communication between the Production and Development instances.
* Verify that both instances can communicate through OCI private networking using their private IP addresses.
* From the Production VM, perform a Telnet connectivity test to the Development VM using the Development VM's private IP address.
* Validate that all configured Security List rules correctly permit the required communication while maintaining subnet isolation.
---

# OCI Networking: Complete Guide to Public/Private Subnets and Instance Communication

## Overview

In Oracle Cloud Infrastructure (OCI), a Virtual Cloud Network (VCN) is the foundational networking component that represents your private network in the cloud. A VCN is defined with a CIDR block (e.g., 10.0.0.0/16) and contains multiple subnets.

Subnets are regional or availability domain-specific divisions within your VCN, and each subnet must be designated as either public or private — a subnet cannot be both simultaneously.


## Public vs Private Subnets

### Public Subnet

A public subnet has a route table that includes a default route (0.0.0.0/0) pointing to an Internet Gateway (IGW) . Because of this route, any compute instance launched in a public subnet is automatically assigned both a public IP address (for internet-facing communication) and a private IP address (drawn from the subnet's CIDR range, e.g., 10.0.1.5). The public IP makes the instance directly accessible from the internet, while the private IP enables internal communication within the VCN.

**Example:**

- Public IP  : 140.238.1.100
- Private IP : 10.0.1.5

### Private Subnet

A private subnet, in contrast, has a route table with a default route (0.0.0.0/0) pointing to a NAT Gateway instead of an IGW. Instances in a private subnet receive only a private IP address — they never receive a public IP. These instances can initiate outbound internet traffic (e.g., downloading patches) through the NAT Gateway, but they cannot be directly reached from the internet. This design is ideal for secure, internal-only servers like development or database instances.

**Example:**
- Private IP : 10.0.4.2



## Important Distinction: Subnet vs Instance IPs
It is crucial to understand that IP addresses are assigned to instances, not to subnets. A subnet merely defines an IP address range (e.g., 10.0.1.0/24) and the route table that determines whether instances inside it get public IPs. When you view a subnet in the OCI Console, you will not see any IP addresses because no instances have been launched yet. The public and private IPs appear only after you launch an instance inside that subnet.


## Launching Instances in Public and Private Subnets
When you create a Prod VM that needs internet access, you select a public subnet during instance creation. The instance automatically receives both a public IP (e.g., 140.238.1.100) and a private IP (e.g., 10.0.1.5). You can then SSH into this VM using its public IP, install software like the telnet utility (`sudo yum install telnet -y`), and verify internet connectivity by pinging 8.8.8.8 or running `telnet 8.8.8.8 80` to test connectivity to Google's public IP.

When you create a Dev VM that should remain isolated from the internet, you select an existing private subnet from the dropdown menu (not "Create new public subnet"). The OCI Console may display a general informational message stating that a public IP is required for internet accessibility — this is a generic cloud rule reminder, not a functional error. You can safely ignore it because your Dev VM is intentionally designed for internal, private communication only. The instance will receive only a private IP (e.g., 10.0.4.2) and no public IP.



## Private Communication Between Instances Across Subnets
One of the most powerful features of OCI networking is that instances in different subnets within the same VCN can communicate privately using their private IP addresses. When the Prod VM (in public subnet with private IP 10.0.1.5) wants to communicate with the Dev VM (in private subnet with private IP 10.0.4.2), it simply sends a request to the Dev VM's private IP address, for example using the command `telnet 10.0.4.2 23`. The Prod VM automatically uses its own private IP (10.0.1.5) as the source address for this traffic — there is no manual selection required between public and private IPs. OCI's internal routing infrastructure recognizes that both IPs belong to the same VCN and forwards the traffic internally, never sending it over the internet.

## Security List Configuration
To enable this private communication, you must configure Security Lists (stateful firewalls attached to subnets). For the Prod VM to send traffic to the Dev VM, you add an egress rule to the Prod subnet's security list with destination = Dev VM's private IP (10.0.4.2), protocol = TCP, and port = 23. For the Dev VM to receive traffic from the Prod VM, you add an ingress rule to the Dev subnet's security list with source = Prod VM's private IP (10.0.1.5), protocol = TCP, and port = 23. These rules work together to permit bidirectional communication on port 23 (telnet).

## What If Instances Are in Different VCNs?
If the Prod VM and Dev VM are launched in different VCNs, they cannot communicate privately by default. To enable private cross-VCN communication, you must establish a Local Peering Gateway (LPG) connection. Requirements include: both VCNs must be in the same region, their CIDR blocks must not overlap, an LPG must be created in each VCN and peered together, route tables must be updated to route traffic to the peer VCN's CIDR via the LPG, and security lists must allow traffic from the peer VCN's CIDR. Without peering, instances in separate VCNs cannot talk privately.




---




# Steps

* **step 1 :** Create a Virtual Cloud Network (VCN) and Use the existing subnets, route tables, and gateways available within the VCN.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a2476a70-968d-4d04-a530-ab9d97383178" />

* **step 2 :** Create and launch a Production (Prod) VM Instance in the existing Public Subnet.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/89c63393-7ad9-40cb-9fb6-e5169fe1fbd1" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/023de20c-25f4-4289-9d43-ac422264be71" />

* **step 3 :** Create and configure a new Security List for the Public Subnet used by the Production VM.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f68f40aa-cb1d-41c2-b511-52eacaee9bb4" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7fbf9d78-3a1a-48a4-b494-af5acdd4bc1c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4e982a94-960a-4aae-a84e-ab2a8500b660" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e5b2722a-1bf2-4b50-b3b3-a9dff37fa6d8" />

`We do not mention a source port because client devices randomly generate high-numbered source ports (e.g., 49152–65535) for every new connection. Leaving it blank matches all source ports, preventing the connection from blocking.`

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/caf03377-743f-4325-a7b8-056ebefeeaab" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ee7c04f8-3960-440a-9326-7932067b7ce3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5a82e6f0-ea12-43d4-9a53-7a7c68604620" />


* **step 4 :**  Associate the new Security List with the Public Subnet and remove any unnecessary default Security Lists to ensure only the required security rules are enforced. 

_OCI allows multiple Security Lists to be attached to the same subnet. When this happens, all rules from all attached Security Lists are combined. As a result, an older or default Security List may unintentionally allow traffic that your new Security List is intended to restrict. To maintain clear and predictable security controls, attach the newly created Security List to the subnet and remove any unused default Security Lists, ensuring that only the intended ingress and egress rules are applied._

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a3ebe350-546c-472a-a9b2-4ee5b73b7bc2" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e4fef970-9dc2-49ca-8820-58fc63807c5a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8d9caeb7-5065-4379-97d8-b872908179e7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e6c2f4ff-f7a8-43a1-b354-13b653c10f8b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/386c9e91-70b0-480d-bc27-a4d3d7b5b6e5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3e764feb-ddf6-4d62-a4db-43c6592ca1a5" />


* **step 5 :** Install the Telnet utility on the Production VM. Test external connectivity by Testing connectivity to Google's public IP using Telnet.
```
sudo -i
```
```
sudo yum install telnet -y
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/13feb721-dd38-4c53-ab6b-1dd6a2de2bbf" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e4df9daa-8b30-4faf-a87f-b67f89a8959d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3568b53a-7de6-45a4-bf20-7c7fcfb40a2f" />



* **step 6 :** Create and launch a Development (Dev) VM Instance in the existing Private Subnet.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/36471a48-754b-4665-bf8c-8c8fbeb30551" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/13af2d3f-f815-4cbd-b429-b7df4c809fb0" />


* **step 7 :** Create and configure a new Security List for the Private Subnet used by the Development VM.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/73c77803-251a-4f36-8b0b-d4b128a2f52c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/58d9bbb7-5b06-4376-ba48-a4bf391adab7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cfb5bfdb-d51c-4afa-ab78-41d268a96a23" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4ba1be25-b302-449b-b22f-dbb2bcff39e6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/63786a74-0e54-4f32-b6c3-cd8a610874fd" />

* **step 8 :** Associate the new Security List with the Private Subnet and remove any unnecessary default Security Lists to ensure only the required security rules are enforced. 

_OCI allows multiple Security Lists to be attached to the same subnet. When this happens, all rules from all attached Security Lists are combined. As a result, an older or default Security List may unintentionally allow traffic that your new Security List is intended to restrict. To maintain clear and predictable security controls, attach the newly created Security List to the subnet and remove any unused default Security Lists, ensuring that only the intended ingress and egress rules are applied._

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/17e9fbc0-7437-45b0-878f-d67e1a549f61" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fcd468f7-6710-4245-a8b5-5a8d39cb1a69" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/882db04c-8980-4513-abdb-ba5a941309eb" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6d2026e3-26d7-4dba-a560-d16bf66e85dd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4b15066e-af61-4ab4-b991-a0465628e52e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8e616351-c09a-4fe2-bf56-a803ceb3ccbb" />



* **step 9 :** Configure the required ingress and egress rules in both Security Lists to allow private communication between the Production and Development instances.

**Production Server**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/26263357-559e-481a-9b5b-cb251fd2d923" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2df49dbd-0bcc-47de-8598-d40c0fd15770" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/864cd3f6-13db-4c62-9e35-0d66799c25d0" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/78f869c3-16b6-4e0e-8458-507ce9936740" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9bc7119a-2f95-4a7f-a079-2f9454b94d67" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c274822d-8832-42ed-9d2d-86a0d859b12b" />


**Development Server**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/323e3371-ddc5-43f9-9152-40fc8d06cab5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c36c02f9-f7e0-4612-bd31-aaa4f4fe79c7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/151939f0-225d-4d57-a955-b351635f5022" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3f9810eb-c467-402e-a48e-06b13e9038da" />


* **step 10 :** From the Production VM, perform a Telnet connectivity test to the Development VM using the Development VM's private IP address.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d5ed043e-acc5-4758-8d3e-f7c9fa675184" />








