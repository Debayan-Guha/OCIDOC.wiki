# RFC 1918
It defines ranges of IP addresses that are reserved for **private networks**. These IPs are **not routable on the public internet** and are used within local networks like homes, offices, and data centers.

# Private Ip(Internal)
It is a non global routable address used for communication within an entriprise's internal netwoek or LAN.
* **Standard Defination :** Defined under RFC1918 for ipv4 , these addressess are reserved exclusively for private internets and are ignored by public internet routers.
* **Routing Scope :** Limited to the local network . They cannot be accessed directly from the public ip without translation.
* **Reserved Range :** 

| Class | Address Range | CIDR Block | Total Addresses |
|------|--------------|------------|----------------|
| A | 10.0.0.0 – 10.255.255.255 | `10.0.0.0/8` | ~16.7 million |
| B | 172.16.0.0 – 172.31.255.255 | `172.16.0.0/12` | ~1 million |
| C | 192.168.0.0 – 192.168.255.255 | `192.168.0.0/16` | ~65,536 |


# Public Ip(External)
It is a global unique identifier assigned to a network interface that is directly connected to the internet.
* **Standard Defination :** These addresss are allocated by the Internet Assigned Numbers Authority (IANA) and are managed through Regional Internet Registries (RIRs) like RIPE.
* **Routing Scope :** Globally routable accross the internet , enabling direct communication between endpoints worldwide.

# NAT(Network Address Translation)
In a network , the process of converting a private ip to a public ip is called NAT.
Example- Imagine you are at a cafe. Your laptop has a private address but the cafe has only one public address for the entire building. You click on Google Search. Your laptop sends a packet from `192.168.1.15`. The router catches it, strips your private ip and puts its own public ip on it `203.0.113.5`. The router makes a note in its NAT Table like `I sent a request from .15 out to google`. Google sends the search request back to the public ip `203.0.113.5`. The router checks its table, sees it was for you, and converts it back to `192.168.1.15` so it reaches your screen.

# DHCP(Dynamic Host Configuration Protocol)
It's only job is to automatically hand out ip addressess to devices when they join a network.
* **DORA process**
  * **D (Discover) :** Your phone shouts, `Hey! is there a DHCP server here? I need an ip address!`.
  * **O (Offer) :** The router (DHCP Server) hears you and say, `Yes, i am here. I have an ip 10.2.1.50 available. Do you want it?`.
  * **R (Request) :** Your phone says, `Great! yes i will take 10.2.1.50 please`.
  * **A (Acknowledge) :** The router says, `Done i have marked .50 as yours. Go ahead`.
* **why fo we use**
  * It save time `No manual typing`.
  * It avoids mistake `No 2 people get the same number`.

# Summary: How Devices Connect
 Devices (phones, laptops) do not have built-in IP addresses. When a device connects to a network, the router assigns a unique **Private IP** address to it via **DHCP**. 

*   **Internal Network (DHCP):** DHCP ensures each device receives a unique Private IP by mapping **1 IP address to 1 MAC Address**. This allows the router to identify each specific piece of hardware within the local network.
*   **External Network (NAT/PAT):** Outside the network, all devices share **one Public IP**. The router uses **Port Numbers** (Port Address Translation) to keep individual data streams separate, ensuring the right information returns to the correct device.


| Device | MAC Address | Internal IP | Request Type | External IP (Public) | Assigned Port |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Laptop** | `AA:BB:CC:11:22:33` | 192.168.1.10 | Loading Google | 203.0.113.5 | Port 10001 |
| **Phone** | `DD:EE:FF:44:55:66` | 192.168.1.11 | Loading YouTube | 203.0.113.5 | Port 10002 |
