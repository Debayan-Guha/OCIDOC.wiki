* **step 1:** First, open the OCI Console, go to Networking → Virtual Cloud Networks, select your compartment, click Create VCN.

***CIDR (Classless Inter-Domain Routing) defines the IP address range for your VCN. In this case, 10.0.0.0/16 means all IPs from 10.0.0.0 to 10.0.255.255 (65,536 total IPs) belong to this VCN. Within this range, you create smaller subnets (e.g., 10.0.1.0/24 for public, 10.0.2.0/24 for private). It establishes the private IP space where all your resources communicate internally without overlapping with other networks.***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/25cc4eb6-b7ab-44db-bfe5-c2083c740947" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ff520a95-5331-43e5-adcc-9d8e63a4ba2d" />


* **step 2:** Create the Internet Gateway (For Public Subnets). An Internet Gateway (IGW) provides your VCN direct connectivity to the public internet.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4c9c5dd1-e541-47c6-8357-e54693b5e6df" />
<img width="1366" height="581" alt="image" src="https://github.com/user-attachments/assets/49ab4b3c-7d57-4a24-95e3-eae274884d72" />
<img width="1366" height="581" alt="image" src="https://github.com/user-attachments/assets/4e0a5a27-2123-44c9-b287-7827aeb2ae0c" />
<img width="1366" height="581" alt="image" src="https://github.com/user-attachments/assets/c7caf59d-e4db-48bd-a57d-036759570d72" />


* **step 3:** Create the NAT Gateway (For Private Subnets). A Network Address Translation (NAT) Gateway allows instances in private subnets to securely download updates from the internet without exposing them to inbound internet traffic.

<img width="1366" height="581" alt="image" src="https://github.com/user-attachments/assets/a2399ca0-3858-46f9-b550-1aea56cd6965" />

* **Ephemeral Public IP :** A temporary IP address assigned to your resource. It is bound to the lifecycle of the NAT Gateway. This means the IP is permanently deleted the moment you delete the gateway. It is best suited for testing, short-term environments, and cost-saving scenarios where a fixed address is not required.
* **Reserved Public IP :** A persistent IP address that remains in your account even if you delete the NAT Gateway. It can be easily reassigned to other resources later. This is the ideal choice for production environments. It is especially useful when you need a fixed IP address to whitelist with external partners or firewalls.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a98bcb0c-470e-4412-94b4-f31d1f6f3f48" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/96419d21-4aa2-4d36-ab26-3df289c0fedc" />

* **step 4:** Create Route Tables. It direct traffic leaving your subnets to the correct gateway destination.

**For Public Subnets**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/104ddc59-5871-4663-a86b-e9c050478f74" />

***The destination CIDR block 0.0.0.0/0 represents every possible IP address on the entire internet. When you add this route rule to a route table, you are essentially creating a default catch-all route that tells your VCN: "For any traffic destined to an IP address that is not specifically defined elsewhere in this route table, send it to the specified target gateway." In the context of a public subnet, this target is the Internet Gateway. This is necessary because without the 0.0.0.0/0 route, your VCN would only know how to route traffic internally within its own CIDR range (e.g., 10.0.0.0/16). Any request to an external IP, such as 8.8.8.8 or google.com, would have no matching route and would be dropped, effectively blocking all internet access from your instances. Therefore, 0.0.0.0/0 is the standard way to enable outbound internet connectivity from a public subnet while keeping internal VCN traffic local and secure.***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d5160b4b-4e30-4ea0-a629-21ceddf212b0" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/84a31259-05eb-41b2-a282-79293d38d56d" />



**For Private Subnets**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0ebf266f-6905-4e88-8827-000922980876" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/751e262b-5df3-4314-b93e-60c56f885f0c" />


* **step 5:** Configure Security Lists. Security Lists act as virtual firewalls at the subnet level.

**For Public Subnets**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/75bbd041-1af3-4bd7-a6f3-8548fb43eb4b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d77c32d0-e104-40f4-9a22-6e21863e7f0a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/832f7f33-7565-40cc-9746-4c38491b50e3" />

**For Private Subnets**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/187954b2-f860-4bf0-9cd2-2255d67b7ab9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/944cedd6-41a6-41a5-b571-6e7d0febd2e4" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6bdaed3c-8d82-4219-9824-dded9af164ae" />



* **step 6:** Create the Subnets. Finally, divide your large block of VCN IP addresses into smaller, separate sections—creating functional IP ranges—by using the resources built above.

**Public Subnet**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c07ff8f0-a341-4cf0-9afd-997ab3a7787e" />

* **Regional subnet :** It allows you to launch instances in any availability domain within that region. Think of it like having a parking pass that lets you park in any lot across the city. This is recommended because if one availability domain fails, your instances in other domains stay running.

* **Availability Domain-specific subnet :** It locks you into launching instances only in one specific availability domain. Using the same analogy, this is like a parking pass that only works for one specific lot. If that lot closes, you cannot park anywhere else. This type is useful only for testing or very specific legacy applications.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2733df70-90bc-4fbe-a0d5-7c883c8501a3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9dd43dde-31d3-4531-a689-4b1b3c77fda8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/64f1dd79-7135-4cc5-a8f1-74ec06e05393" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9b0cd7b7-6348-4d3b-8afa-a339e2029c24" />

**Private Subnet**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/87c0b24f-718e-450f-8a76-ad17123991bc" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e333db23-747d-4cc9-838f-14b09206008e" />

* **Public Subnet :** Can have public IP, reachable from internet
* **Private Subnet :** No public IP, only reachable within VCN

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2dc38f79-0ee7-4439-aef7-4ee916de22f8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/91c4be16-32c3-40cc-8560-fcd4e7bc9634" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5c63b123-5ff8-43cf-9caf-72d5fdbc4bd6" />












