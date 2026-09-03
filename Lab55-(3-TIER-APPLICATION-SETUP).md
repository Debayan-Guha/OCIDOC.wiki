# setting up loadbalancer

**step 1:-**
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

**step 2:-**
<img width="1361" height="579" alt="image" src="https://github.com/user-attachments/assets/88d3b674-137c-45a0-a601-c42322d927fe" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/77537140-d824-4803-b06d-282582980dd6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/45cba86c-faf3-4fa5-b9e2-75d4f25c2fad" />

**step 3:-**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/05ee1343-c654-44d9-86c5-e2b8868edddf" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4174e708-d30c-4cf2-92b6-3fb085cbec20" />

When a **single service/application** needs to handle more traffic or provide **high availability**, we run **multiple replicas of that service on different Compute Instances**. The **Backend Set** groups these backend instances together.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5e4622f1-0a0a-4cda-a37a-18c7045f8fd3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/abc3cd48-5fc7-4100-9a27-b38bc8f7f70e" />













