| Aspect | Ping | Telnet |
| :--- | :--- | :--- |
| **Protocol** | ICMP (Internet Control Message Protocol) | TCP (Transmission Control Protocol) |
| **Port** | No port number | Uses specific port (e.g., 23, 80, 22) |
| **Purpose** | Test if host is reachable and alive | Test if a specific service/port is open and listening |
| **Output** | Shows response time, packet loss, TTL | Shows connection established or refused |
| **Layer** | Network Layer (Layer 3) | Application Layer (Layer 4/7) |
| **Use Case** | Basic connectivity testing | Service-specific connectivity testing |
| **Test Works Result** | Ping works: Network path exists, VM is alive | Telnet works: Specific service (port) is listening |
| **Test Fails Result** | Ping fails: Network down, firewall blocking ICMP, or VM dead | Telnet fails: Service not running, firewall blocking that port, or network issue |

<img width="1447" height="763" alt="image" src="https://github.com/user-attachments/assets/57226ea8-ee36-4628-8684-777e433bd615" />
