# 3 tier

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2bff71c6-ebcd-4f9b-b61d-345989908659" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d4b65d35-af03-4c34-87c2-cd9a76d2d471" />
<img width="1376" height="768" alt="Gemini_Generated_Image_70qc7o70qc7o70qc" src="https://github.com/user-attachments/assets/0baf418a-4933-4b74-95b1-a41e2bcd298e" />


# setting up loadbalancer and run application

- **step 1:-**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4a9252d6-0262-4a79-928d-f3ac4889ebfe" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a888a89d-f474-43e7-b023-51ccc3ab611a" />


**OCI Load Balancer (LB) vs OCI Network Load Balancer (NLB)**

| **Category** | **OCI Load Balancer (LB)** | **OCI Network Load Balancer (NLB)** |
|---|---|---|
| **Works at** | **Layer 7 (Application Layer)**<br>**Layer 4 (Transport Layer)** | **Layer 3 (Network Layer)**<br>**Layer 4 (Transport Layer)** |
| **Mainly used for** | **Web applications, APIs, and HTTP/HTTPS traffic** | **High-performance and low-latency network traffic** |
| **Mainly useful for** | **Web applications and APIs** | Applications that require fast forwarding of network connections |
| **HTTP/HTTPS** | Supports **HTTP and HTTPS** | Does not provide application-level HTTP routing |
| **TCP** | Supported | Supports **TCP** |
| **UDP** | Not the primary use case | Supports **UDP** |
| **SSL/TLS termination** | Supports **SSL/TLS termination** | Not provided |
| **URL-based routing** | Can perform **URL-based routing** | No URL-based routing |
| **Host-based routing** | Can perform **host-based routing** | No host-based routing |
| **Session persistence** | Supports **session persistence (sticky sessions)** | Not provided |
| **Advanced traffic distribution** | Supports advanced traffic distribution | Designed for high-performance traffic |
| **Health checks** | Supports health checks for backend servers | Supports backend health checks |
| **Client source IP** | Does not focus on source IP preservation | Preserves the **client source IP address** |
| **Layer 7 routing** | Application-aware | Does not provide advanced Layer 7 routing |
| **Latency** | Optimized for web/application traffic | Provides very low latency |
| **Performance** | Best for web applications and APIs | Designed for high-performance traffic |
| **Application-aware** | Yes | No |
| **Network-aware** | Yes | Yes |
| **Best for** | **Web applications, APIs, HTTP/HTTPS traffic** | **TCP/UDP, high-throughput, low-latency network traffic** |

**Features**

| **OCI Load Balancer (LB)** | **OCI Network Load Balancer (NLB)** |
|---|---|
| Supports **HTTP and HTTPS** | Supports **TCP** |
| Supports **SSL/TLS termination** | Supports **UDP** |
| Can perform **URL-based routing** | Designed for high-performance traffic |
| Can perform **host-based routing** | Provides very low latency |
| Supports **session persistence (sticky sessions)** | Preserves the **client source IP address** |
| Supports advanced traffic distribution | Does not provide advanced Layer 7 routing |
| Supports health checks for backend servers | No URL-based routing |
| Can distribute traffic across multiple backend servers | No host-based routing |
| Best for **web applications and APIs** | Does not provide application-level HTTP routing |

**Use Cases**

| **#** | **OCI Load Balancer (LB)** | **OCI Network Load Balancer (NLB)** |
|---:|---|---|
| **1** | **Websites**<br>└── Load balance traffic between multiple web servers | **TCP Applications**<br>└── Distribute TCP connections across backend servers |
| **2** | **Web Applications**<br>└── Distribute HTTP/HTTPS requests across application servers | **UDP Applications**<br>└── Distribute UDP traffic across backend servers |
| **3** | **REST APIs**<br>└── Distribute API requests across multiple backend servers | **Gaming Applications**<br>└── Handle low-latency game traffic |
| **4** | **HTTPS Applications**<br>└── Handle SSL/TLS termination | **DNS Services**<br>└── Distribute DNS traffic across DNS servers |
| **5** | **URL-Based Routing**<br>└── `/api` → API Servers<br>└── `/app` → Application Servers<br>└── `/admin` → Admin Servers | **Real-Time Applications**<br>└── Handle latency-sensitive network traffic |
| **6** | **Host-Based Routing**<br>└── `api.example.com` → API Servers<br>└── `app.example.com` → Application Servers | **Voice Applications**<br>└── Handle real-time voice communication traffic |
| **7** | **High Availability**<br>└── Send traffic only to healthy backend servers | **Video / Media Applications**<br>└── Handle high-performance network connections |
| **8** | **Session-Based Applications**<br>└── Maintain user sessions using session persistence | **IoT Applications**<br>└── Distribute TCP/UDP connections from IoT devices |
| **9** | **E-Commerce Websites**<br>└── Distribute shopping and checkout traffic | **Custom TCP Applications**<br>└── Load balance applications using custom TCP protocols |
| **10** | **Enterprise Portals**<br>└── Balance traffic across multiple application servers | **High-Performance Applications**<br>└── Handle large volumes of network traffic |
| **11** | **Public-Facing Applications**<br>└── Provide a single public entry point for users | **Low-Latency Applications**<br>└── Minimize load-balancing overhead |
| **12** | **API Gateways / Backend APIs**<br>└── Distribute large numbers of HTTP/HTTPS API requests | **Source IP-Based Applications**<br>└── Preserve the original client source IP |
| **13** | **Multi-Tier Applications**<br>└── Distribute web/application tier traffic | **IP-Based Access Control**<br>└── Backend can use the original client IP for access decisions |
| **14** | **SSL/TLS Offloading**<br>└── Handle HTTPS encryption at the Load Balancer | **Network Services**<br>└── Distribute network-level connections across servers |
| **15** | **Application Health Monitoring**<br>└── Remove unhealthy backend servers from traffic | **Real-Time Communication**<br>└── Support latency-sensitive communication systems |
| **16** | **Scalable Web Applications**<br>└── Add or remove backend servers without changing the client endpoint | **High-Throughput Services**<br>└── Handle large amounts of TCP/UDP traffic efficiently |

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


