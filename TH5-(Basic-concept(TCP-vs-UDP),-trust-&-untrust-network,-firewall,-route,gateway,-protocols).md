# Trust and Untrust Network

A **Trusted Network** and an **Untrusted Network** represent different **security zones** based on the level of control, verification, and risk associated with users, devices, and network traffic.

## 1. Trusted Network

A **Trusted Network** is an internal, secured, and controlled network where users, systems, and devices are known, authenticated, and managed by the organization.

* **Characteristics**

   - Managed and monitored by the organization
   - Strong authentication and authorization
   - Lower risk of malicious activity

* **Examples**

   - Corporate internal office network
   - Private subnet inside cloud environments
   - Data center LAN
   - Internal application servers
   - Database tier
   - Backend services

***These resources are not directly accessible from the internet.***


## 2. Untrusted Network

An **Untrusted Network** is any external, public, or third-party network that the organization does not fully control.Traffic from these networks is considered risky until verified.

* **Characteristics**

   - Public or external access
   - Higher exposure to cyber attacks
   - User/device identity is unknown

* **Examples**

   - Internet
   - Public Wi-Fi (airports, cafés, hotels)
   - Public-facing endpoints
   - Internet Gateway traffic
   - External users

***These are considered risky and require validation.***

---

# TCP VS UDP

## 1. TCP (Transmission Control Protocol)

**TCP** is a **connection-oriented** protocol that ensures reliable and ordered communication between devices.Before sending data, TCP establishes a connection using the **3-way handshake / ack**.

* **Characteristics**

   - Connection-oriented communication
   - Reliable data transfer
   - Guarantees packet delivery
   - Maintains packet order
   - Error detection and correction
   - Higher overhead
   - Slower than UDP

* **Common Use Cases**

   - Web browsing (**HTTP/HTTPS**)
   - Email (**SMTP, POP3, IMAP**)
   - File transfer (**FTP, SFTP**)
   - Database connections
   - Banking and payment systems
   - APIs requiring reliable communication

* **TCP Connection Flow (3-Way Handshake)***

TCP first creates a connection before transferring data.

```text
Client                 Server
   | ---- SYN -------> |
   | <--- SYN-ACK ---- |
   | ---- ACK -------> |
Connection Established
```

**Meaning**

- **SYN** → Request to start communication
- **SYN-ACK** → Server accepts request
- **ACK** → Client confirms connection

***TCP is used when reliability and guaranteed delivery are important.***

## 2. UDP (User Datagram Protocol)

**UDP** is a **connectionless** protocol that sends data without establishing a connection first. It prioritizes **speed and low latency** over reliability.

* **Characteristics**

   - Connectionless communication
   - Faster than TCP
   - No guarantee of packet delivery
   - No packet ordering
   - No retransmission mechanism
   - Low overhead
   - Low latency communication

* **Common Use Cases**

   - Video streaming
   - Online gaming
   - DNS queries
   - VoIP (voice/video calls)
   - Live broadcasting
   - Real-time applications

***UDP is used when speed is more important than guaranteed delivery.***

---

# Firewall

A **Firewall** is a **network security system** that monitors and controls **incoming and outgoing traffic** based on predefined security rules. It acts as a **barrier between trusted and untrusted networks**, helping protect systems from unauthorized access, attacks, and malicious traffic.

* **Purpose**

   - Protect servers from hacking attempts
   - Prevent unauthorized access
   - Block malware and suspicious traffic
   - Allow only required ports and protocols
   - Enforce network security policies
   - Protect applications and databases

***A firewall acts like a security guard that decides what traffic can enter or leave the network.***

## How a Firewall Works

A firewall checks network traffic and decides whether to **allow or block** it based on predefined rules.

It inspects traffic using:

* **Traffic Inspection Parameters**

   - Source IP Address
   - Destination IP Address
   - Port Number
   - Protocol (**TCP/UDP**)
   - Connection state

### Example

```text
Rule:
Allow TCP traffic on port 443

Request:
User → HTTPS Request → Port 443

Firewall:
✔ Allowed
```

```text
Rule:
Block SSH access from public internet

Request:
Unknown User → Port 22

Firewall:
✘ Blocked
```

**Example**

```text
Request Sent → Connection remembered
Response Packet → Automatically allowed
```

***Modern cloud firewalls are mostly stateful.***

---

# Common Allowed Ports

| Port | Protocol | Purpose |
|-------|----------|----------|
| 22 | SSH | Remote server access |
| 80 | HTTP | Website traffic |
| 443 | HTTPS | Secure website traffic |
| 3306 | MySQL | Database access |
| 5432 | PostgreSQL | Database access |
| 8080 | HTTP Alternate | Application server |

---

# Route

A **Route** defines **where network traffic should go** based on its destination. In cloud and enterprise networks, routes are managed using a **Route Table**, which contains rules for directing traffic to the correct gateway or destination.


* **Route Table Components**

| Component | Description |
|------------|-------------|
| Destination CIDR | The target network range |
| Target | Gateway/device used to forward traffic |


* **Example Route Table**

| Destination CIDR | Target |
|------------------|--------|
| 0.0.0.0/0 | Internet Gateway |
| 10.0.0.0/16 | Local VCN Network |

**Meaning**

```text
0.0.0.0/0
```

Represents **all IPv4 addresses**.

This means:

- Any traffic that does not match a more specific route
- Is treated as internet traffic
- Sent to the **Internet Gateway**

## How Route Works

Example:

```text
Server wants to access google.com
        ↓
Checks Route Table
        ↓
Destination = Internet
        ↓
Traffic forwarded to Internet Gateway
        ↓
Request goes outside network
```

---

# Gateway

A **Gateway** is a **networking component** that connects one network to another network.

In **OCI (Oracle Cloud Infrastructure)**, gateways enable communication between a **VCN (Virtual Cloud Network)** and external or internal networks such as the **internet, OCI services, or on-premises environments**.

## Types of Gateways in OCI

* **1. Internet Gateway (IGW)**

An **Internet Gateway (IGW)** allows direct communication between an **OCI VCN** and the **public internet**. It enables resources in **public subnets** to send and receive internet traffic.

**Used For**

   - Public-facing websites
   - Public APIs
   - Internet access for compute instances
   - Public subnets

***Use Internet Gateway only for resources that must be publicly accessible.***

* **2. NAT Gateway**

A **NAT (Network Address Translation) Gateway** allows **private instances** to access the internet **without allowing inbound internet traffic**. This means private servers can download updates or packages securely but cannot be directly accessed from the internet.

**Used For**

   - OS updates
   - Software installation
   - Package downloads
   - Secure outbound internet access


***Private instances can access the internet, but the internet cannot directly access them.***

* **3. Service Gateway**

A **Service Gateway** provides **private access** from a **VCN to OCI services** without using the public internet.
Traffic stays inside Oracle's private network.

**Used For**

   - Accessing Object Storage privately
   - Secure OCI service communication
   - Private cloud architecture

***No public internet is involved in the communication.***

* **4. Dynamic Routing Gateway (DRG)**

A **Dynamic Routing Gateway (DRG)** connects an **OCI VCN** with **external private networks**.

It is mainly used for hybrid cloud or enterprise connectivity.

* **Connects To**

   - On-premises data centers
   - Other cloud providers
   - Multiple VCNs
   - Hybrid cloud environments

***DRG is used when private communication between networks is required.***










