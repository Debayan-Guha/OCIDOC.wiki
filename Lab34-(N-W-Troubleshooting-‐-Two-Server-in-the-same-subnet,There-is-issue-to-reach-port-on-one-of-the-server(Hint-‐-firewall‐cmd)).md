# Problem 
Despite successful ping connectivity and correctly configured OCI Security List or NSG rules, access to specific ports such as 80, 8080, 22, or 443 between Server A and Server B fails. This indicates that the issue is not at the cloud networking level, since ICMP traffic (ping) is allowed and reaches the destination. The problem likely resides at the operating system level on the target server, specifically with the Linux firewall (firewalld). Unlike ICMP, TCP or UDP traffic to specific ports can be independently blocked by firewalld, which maintains its own set of rules. Even if the OCI security layer permits the traffic, firewalld on the target server may not have the required ports opened or may have default deny rules that override any allowed cloud-level configurations. Therefore, for the traffic to succeed, the administrator must explicitly add the required ports (e.g., 80, 22, 443) to firewalld's allowed list or disable the firewall temporarily for testing. This scenario highlights the importance of managing both cloud-level security lists and instance-level firewalls to ensure complete end-to-end connectivity.




# Firewall

## VCN Level vs Instance Level Firewall

| Firewall | Location | Scope | Configuration |
| :--- | :--- | :--- | :--- |
| **Security List** | VCN/Subnet level | Affects ALL instances in subnet | OCI Console |
| **Network Security Group (NSG)** | VCN level | Affects specific instances (grouped) | OCI Console |
| **OS Firewall** | Instance level | Affects only that single VM | Inside VM (iptables, firewalld) |

## What happens if the firewall is disable
When a firewall is completely turned off, it acts exactly like a house that has had its front door completely removed, stripping away every single security check and leaving every port entirely exposed to the network . Without this protective barrier, the operating system stops filtering, monitoring, or dropping incoming packets, meaning that any network traffic can travel straight into the core of your server without being questioned or blocked . While this sounds like it would make connecting easier, it actually triggers two major problems: first, it creates a massive security vulnerability because malicious bots and hackers can freely scan your system to exploit any exposed service or weak password, and second, it completely fails to fix your connectivity issue . This happens because disabling a firewall merely clears the path but does not automatically launch your web software; since your application remains turned off, the server's operating system still receives the incoming data packet, finds no active program waiting to process it, and immediately sends back the exact same `Connection refused` error .


## When to Use Which

| Scenario | Use VCN Firewall | Use OS Firewall |
| :--- | :--- | :--- |
| **Allow traffic between subnets** | ✅ Yes | ❌ No |
| **Allow public internet access (inbound)** | ✅ Yes | ❌ No |
| **Block specific port on all VMs** | ✅ Yes (Security List) | ❌ No |
| **Block specific port on ONE VM** | ❌ No | ✅ Yes (OS firewall) |
| **Allow SSH from specific office IP** | ✅ Yes | ❌ No |
| **Fine-grained app-level filtering** | ❌ No | ✅ Yes |
| **Rate limiting connections** | ❌ No | ✅ Yes |


## Hybrid Approach (Best Practice)

```text
                    ┌─────────────────────────┐
                    │   Internet Request      │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │  VCN Firewall (SL/NSG)  │ ← First line of defense
                    │  - Allow/Block by IP    │   (Subnet level)
                    │  - Allow/Block by Port  │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │   Instance OS Firewall  │ ← Second line of defense
                    │  - iptables/firewalld   │   (Per VM level)
                    │  - App-specific rules   │
                    │  - Rate limiting        │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │      Application        │
                    └─────────────────────────┘

```


# Steps

* **step 1:** Run commands from Server A (hub-prod-vm) to confirm ICMP works but TCP port 80 fails with a "No route to host" error (typical of firewalld blocking).
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/35b4ee0e-07e2-47e8-b791-9fef570bf615" />

**VM**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/595f1182-1c54-40b0-a941-c121e3ccc428" />

**Development** 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e9b0708d-ba74-4845-9a19-f59e064f8513" />
**Production**
<img width="1225" height="531" alt="image" src="https://github.com/user-attachments/assets/e2d23600-ff35-4643-a89c-aceabe91ed29" />


* **step 2:** Access Server B (Development) using SSH Tunneling via Server A (Production) and check the active firewall status.
  
**Production**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b3a86253-d215-47f3-9b17-c4027f4127b8" />
**Development** 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/484c6a32-5aa4-49a3-bf79-fcbb7e8ae55e" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ecf3aec9-1653-48cd-88d1-51ab49374154" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a016f4bd-5823-4a76-a489-f5ea9ac99924" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3e4b2d46-7199-4178-82fa-4e10d9494516" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ecf2d5fb-9f29-471a-8a4d-8dc59836e8a8" />
<img width="753" height="355" alt="image" src="https://github.com/user-attachments/assets/9b150a63-46e5-44e6-a769-1aded0adf5ea" />

```
# Enable the firewall permanently (configures it to start automatically on reboot)
sudo systemctl enable firewalld
```
```
#  Disable the firewall permanently (prevents it from starting on reboot)
systemctl disable firewalld
```
```
# Start the firewall immediately (turns it on right now for your current session)
sudo systemctl start firewalld
```
```
# Stop the firewall immediately (turns it off for your current session)
sudo systemctl stop firewalld

```
```
systemctl status firewalld
```
<img width="900" height="437" alt="image" src="https://github.com/user-attachments/assets/68cefcf2-9099-4036-a3f6-7eabe60bfeb5" />


* **step 3:** Inspect the current firewall rules to identify blocked ports.
```
sudo firewall-cmd --list-all
```
<img width="900" height="437" alt="image" src="https://github.com/user-attachments/assets/0021a8ef-548b-48ba-9b87-31a49caed8ff" />

Based on the terminal screenshot, the output confirms that the application traffic failure is entirely caused by an OS-level network block managed by the Linux firewall daemon (firewalld). Linux operating systems employ a strict Default Deny security strategy, controlled by the line target: default, which means all incoming network traffic is blocked by default unless it matches an explicit exception rule. When inspecting the output to diagnose the issue, the root cause becomes immediately visible by looking at the services: and ports: lines: the firewall explicitly allows only ssh (Port 22) and dhcpv6-client, while the ports: line remains completely blank. According to the foundational engineering rule of firewall inspection, if a target port (such as 80, 8080, or 443) is entirely missing from these whitelist fields, the host operating system will automatically drop or reject that specific TCP traffic. This explains the exact asymmetry of the problem where administrative SSH connections through your tunnel succeed, but standard web or application traffic fails with a connection error.



* **step 4:** Add the required port permanently to the OS firewall configuration and Reload the firewall service to apply changes without disrupting traffic and Verify that the port is open.

```
sudo -i
```
```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```
```
firewall-cmd --reload
```
```
firewall-cmd --list-ports
```
<img width="884" height="568" alt="image" src="https://github.com/user-attachments/assets/e4a40842-85aa-40f4-b55a-088c5a60b18c" />

```
sudo firewall-cmd --permanent --remove-port=80/tcp
```

* **step 5:** Test connectivity from the Server A (Production) .
<img width="884" height="568" alt="image" src="https://github.com/user-attachments/assets/f81d9efc-9a13-488d-9fdf-58ccd196ae97" />

Your screenshot shows that network traffic successfully bypasses all your firewall rules and reaches your destination server, but it fails to connect because no application is running or listening on port 80 to process the request . In networking, when a firewall blocks traffic, a connection attempt will simply hang and eventually time out without getting any response at all. Because you received an immediate `Connection refused` message instead of a timeout, it proves that both your OCI security rules and your local Linux firewall are open, configured correctly, and actively letting the data pass through. The failure happens entirely at the final application stage: the Linux operating system on your development server looked for a running software service (like Nginx, Apache, or a backend app) assigned to manage port 80, found nothing there, and automatically sent back a rejection packet .


* **step 6:** Start a Listener on Dev VM to Avoid "Connection Refused"
```
sudo python3 -m http.server 80
```
Leave it running. It will stay active and listen for connections.
 
<img width="884" height="568" alt="image" src="https://github.com/user-attachments/assets/7b57b5c2-0eba-48af-af9f-e46294cabbad" />


<img width="884" height="568" alt="image" src="https://github.com/user-attachments/assets/6241d058-4aaf-460a-8580-2bd279b03284" />

After checking close that listener.

<img width="884" height="568" alt="image" src="https://github.com/user-attachments/assets/50b4b106-b733-4035-a5fe-cfa07f326a9d" />





