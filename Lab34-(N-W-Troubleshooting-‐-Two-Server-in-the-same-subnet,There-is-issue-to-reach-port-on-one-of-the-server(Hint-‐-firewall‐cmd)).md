# Problem 
Despite successful ping connectivity and correctly configured OCI Security List or NSG rules, access to specific ports such as 80, 8080, 22, or 443 between Server A and Server B fails. This indicates that the issue is not at the cloud networking level, since ICMP traffic (ping) is allowed and reaches the destination. The problem likely resides at the operating system level on the target server, specifically with the Linux firewall (firewalld). Unlike ICMP, TCP or UDP traffic to specific ports can be independently blocked by firewalld, which maintains its own set of rules. Even if the OCI security layer permits the traffic, firewalld on the target server may not have the required ports opened or may have default deny rules that override any allowed cloud-level configurations. Therefore, for the traffic to succeed, the administrator must explicitly add the required ports (e.g., 80, 22, 443) to firewalld's allowed list or disable the firewall temporarily for testing. This scenario highlights the importance of managing both cloud-level security lists and instance-level firewalls to ensure complete end-to-end connectivity.




# Firewall

## VCN Level vs Instance Level Firewall

| Firewall | Location | Scope | Configuration |
| :--- | :--- | :--- | :--- |
| **Security List** | VCN/Subnet level | Affects ALL instances in subnet | OCI Console |
| **Network Security Group (NSG)** | VCN level | Affects specific instances (grouped) | OCI Console |
| **OS Firewall** | Instance level | Affects only that single VM | Inside VM (iptables, firewalld) |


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
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ebade5d3-7192-4e0d-ac2a-12b0f8664cc1" />

* **step 2:** Log into Server B  via Server A using ssh and check if firewalld is running.
  - Add the Key Locally
  - Set File Permissions (If needed)
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3a0c2352-8f17-4f81-bf3f-1030f546a88a" />



















