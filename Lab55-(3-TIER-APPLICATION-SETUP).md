# 3 tier

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2bff71c6-ebcd-4f9b-b61d-345989908659" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d4b65d35-af03-4c34-87c2-cd9a76d2d471" />
<img width="1376" height="768" alt="Gemini_Generated_Image_70qc7o70qc7o70qc" src="https://github.com/user-attachments/assets/0baf418a-4933-4b74-95b1-a41e2bcd298e" />


# setting up loadbalancer and run application

- **step 1:-**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4a9252d6-0262-4a79-928d-f3ac4889ebfe" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a888a89d-f474-43e7-b023-51ccc3ab611a" />


**1. OCI Load Balancer (LB)**

OCI Load Balancer works at:

- **Layer 7 (Application Layer)**
- **Layer 4 (Transport Layer)**

It is mainly used for **web applications, APIs, and HTTP/HTTPS traffic**.

**Features**

- Supports **HTTP and HTTPS**
- Supports **SSL/TLS termination**
- Can perform **URL-based routing**
- Can perform **host-based routing**
- Supports **session persistence (sticky sessions)**
- Supports advanced traffic distribution
- Supports health checks for backend servers
- Can distribute traffic across multiple backend servers
- Best for **web applications and APIs**

```text
OCI LOAD BALANCER
=================

SMART
WEB APPLICATION
HTTP/HTTPS
APPLICATION-AWARE
URL ROUTING
HOST ROUTING
SSL/TLS
SESSION PERSISTENCE
HEALTH CHECKS
API TRAFFIC
```

**Use Cases**

```text
1. Websites
   └── Load balance traffic between multiple web servers

2. Web Applications
   └── Distribute HTTP/HTTPS requests across application servers

3. REST APIs
   └── Distribute API requests across multiple backend servers

4. HTTPS Applications
   └── Handle SSL/TLS termination

5. URL-Based Routing
   └── /api    → API Servers
   └── /app    → Application Servers
   └── /admin  → Admin Servers

6. Host-Based Routing
   └── api.example.com → API Servers
   └── app.example.com → Application Servers

7. High Availability
   └── Send traffic only to healthy backend servers

8. Session-Based Applications
   └── Maintain user sessions using session persistence

9. E-Commerce Websites
   └── Distribute shopping and checkout traffic

10. Enterprise Portals
    └── Balance traffic across multiple application servers

11. Public-Facing Applications
    └── Provide a single public entry point for users

12. API Gateways / Backend APIs
    └── Distribute large numbers of HTTP/HTTPS API requests

13. Multi-Tier Applications
    └── Distribute web/application tier traffic

14. SSL/TLS Offloading
    └── Handle HTTPS encryption at the Load Balancer

15. Application Health Monitoring
    └── Remove unhealthy backend servers from traffic

16. Scalable Web Applications
    └── Add or remove backend servers without changing the client endpoint
```

**2. OCI Network Load Balancer (NLB)**

OCI Network Load Balancer works at:

- **Layer 3 (Network Layer)**
- **Layer 4 (Transport Layer)**

It is designed for **high-performance and low-latency network traffic**.

It is mainly useful for applications that require fast forwarding of network connections.

**Features**

- Supports **TCP**
- Supports **UDP**
- Designed for high-performance traffic
- Provides very low latency
- Preserves the **client source IP address**
- Does not provide advanced Layer 7 routing
- No URL-based routing
- No host-based routing
- Does not provide application-level HTTP routing

```text
OCI NETWORK LOAD BALANCER
=========================

FAST
NETWORK TRAFFIC
TCP/UDP
LOW LATENCY
HIGH PERFORMANCE
SOURCE IP PRESERVATION
NETWORK-AWARE
```

**Use Cases**

```text
1. TCP Applications
   └── Distribute TCP connections across backend servers

2. UDP Applications
   └── Distribute UDP traffic across backend servers

3. Gaming Applications
   └── Handle low-latency game traffic

4. DNS Services
   └── Distribute DNS traffic across DNS servers

5. Real-Time Applications
   └── Handle latency-sensitive network traffic

6. Voice Applications
   └── Handle real-time voice communication traffic

7. Video / Media Applications
   └── Handle high-performance network connections

8. IoT Applications
   └── Distribute TCP/UDP connections from IoT devices

9. Custom TCP Applications
   └── Load balance applications using custom TCP protocols

10. High-Performance Applications
    └── Handle large volumes of network traffic

11. Low-Latency Applications
    └── Minimize load-balancing overhead

12. Source IP-Based Applications
    └── Preserve the original client source IP

13. IP-Based Access Control
    └── Backend can use the original client IP for access decisions

14. Network Services
    └── Distribute network-level connections across servers

15. Real-Time Communication
    └── Support latency-sensitive communication systems

16. High-Throughput Services
    └── Handle large amounts of TCP/UDP traffic efficiently
```

- **step 2:-**
<img width="1361" height="579" alt="image" src="https://github.com/user-attachments/assets/88d3b674-137c-45a0-a601-c42322d927fe" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/77537140-d824-4803-b06d-282582980dd6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/45cba86c-faf3-4fa5-b9e2-75d4f25c2fad" />

- **step 3:-**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/05ee1343-c654-44d9-86c5-e2b8868edddf" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4174e708-d30c-4cf2-92b6-3fb085cbec20" />

When a **single service/application** needs to handle more traffic or provide **high availability**, we run **multiple replicas of that service on different Compute Instances**. The **Backend Set** groups these backend instances together.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5e4622f1-0a0a-4cda-a37a-18c7045f8fd3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/abc3cd48-5fc7-4100-9a27-b38bc8f7f70e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/eca990fa-48e1-4e62-baf3-4dd71416ead0" />

- **step 4:-**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a1fc637e-725a-4c75-8e60-9e761ce1a811" />
<img width="622" height="758" alt="image" src="https://github.com/user-attachments/assets/e4a1491e-8bd7-44fe-9b6d-1e9fe36ef181" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3aa7f21c-1977-47bf-b163-4d4720994a77" />

- **step 5:-**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3c524a9c-0aaf-4e68-b3ed-1f556dcc8a95" />

A load balancer's health is critical when at least one of its backend sets returns a status of "Critical". This status is determined by the health check policy you've set up for each backend server in that set. A backend server is marked unhealthy if it fails to respond to the health check as expected.



1. **checking backend running or stop**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bc91bb56-8547-486f-92be-e8edc6322b84" />

2. **checking hub security list as loadbalancer is configured to use the hub subnet security list**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/82d29310-4415-492d-83a9-a5d5dc7e1aa1" />

The Hub security list is missing two critical rules.

First, there is no **ingress rule** allowing users from the internet to access the application on port 80, which means external traffic cannot reach the load balancer.

Second, the **egress rules** do not include a rule for the load balancer to forward requests to the backend servers on port 80, preventing the load balancer from communicating with the instances in the spoke VCN.

Without these rules, the load balancer cannot receive user traffic or send health checks to the backend servers, which is why the health status remains **"Critical"**.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/30e0c046-d95f-4e86-a027-de79389e3f30" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/610d3f0c-a44f-4dad-aee2-a600491528bd" />


3. **checking backend security list**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f5260b1c-ce38-4726-97fe-17a5b6ba164e" />

Current backend security list **does not have ingress rules** that explicitly allow traffic from the load balancer to reach your application instances.

Even though the instances are running and the application is listening on the correct port, the security list is blocking the traffic because there is no rule permitting it. This is why the load balancer health checks are failing and showing a "Critical" status.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2459659e-b062-4103-9e74-7a3b5a0566bf" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/610d3f0c-a44f-4dad-aee2-a600491528bd" />


4. **checking backend port 80 is open or not (os level)**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9542ac4c-8f59-4cb8-aff1-5f7a21d49e8b" />

The OS-level firewall on the backend instance is actively blocking incoming traffic on all ports except SSH (port 22). This prevents the load balancer from Reaching the application on port 80 and Performing health checks on the configured health check port

<img width="816" height="469" alt="image" src="https://github.com/user-attachments/assets/1fbe2d68-3587-4793-baf4-408feb2493e8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/19a83431-2330-412a-a7e2-0c2d749dddc6" />


5. **checking backennd port 80 is listening or not**

<img width="662" height="194" alt="image" src="https://github.com/user-attachments/assets/4333be5d-0d07-4f43-b5ec-2c8dafc580cf" />

Checking the backend instance confirms that **no process or application is currently running and listening on port 80**. This means that There is no service to accept incoming connections from the load balancer and The load balancer cannot establish a connection to the backend instance and Health checks fail because there is no response from the application

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3f3e7791-cbcb-4f97-850f-4737476a7506" />


- **step 6:-** Setup for run the application

```bash
sudo dnf install git -y
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/98fb1e91-db95-48e1-a4fd-31700798185d" />
<img width="635" height="251" alt="image" src="https://github.com/user-attachments/assets/fbba9226-0536-44d0-b2e0-e67bf38a36d6" />


```bash
sudo dnf install httpd -y
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7ca80193-415e-4727-bd38-cbcac6dd6b8e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7b4821bd-1c8b-4686-8cba-958c0c49130b" />


- **step 7:-** Run the application
<img width="1163" height="328" alt="image" src="https://github.com/user-attachments/assets/648beaf4-873f-4918-a799-90ce67bef539" />
<img width="1163" height="328" alt="image" src="https://github.com/user-attachments/assets/e2df4376-51a5-4e7f-bfb1-9b3ada98d4f5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/058f79ed-8f5c-4497-9a80-10a176815722" />


