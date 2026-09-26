# LAB 67: Prepare DR and Establish Inter-Region Hub Connectivity Using DRG and RPC

## Lab Overview
* **Primary Region:** Ashburn (`us-ashburn-1`)
* **DR (Secondary) Region:** Hyderabad (`ap-hyderabad-1`) or Phoenix (`us-phoenix-1`)
* **Objective:** Prepare a Disaster Recovery (DR) environment in a secondary OCI region, establish private inter-region connectivity using a Dynamic Routing Gateway (DRG) and Remote Peering Connection (RPC), and validate private IP communication.

---

## Architecture Overview

| Region | Resource | CIDR / Details |
| :--- | :--- | :--- |
| **Ashburn (Primary)** | Hub VCN | `10.0.0.0/24` |
| | Public Subnet | `10.0.0.0/25` |
| | Private Subnet | `10.0.0.128/25` |
| | Bastion VM | `10.0.0.x` |
| **DR Region** | Hub VCN | `10.0.2.0/24` |
| | Public Subnet | `10.0.2.0/25` |
| | Private Subnet | `10.0.2.128/25` |
| | Test VM | `10.0.2.x` |

### High-Level Architecture Flow
```text
Ashburn Region (Primary)
------------------------------------------------
Hub VCN (10.0.0.0/24)
      |
     DRG
      |
     RPC
================ OCI Backbone Network ================
     RPC
      |
     DRG
      |
Hub VCN (10.0.2.0/24)
------------------------------------------------
DR Region (Hyderabad / Phoenix)
```

---

## Implementation Steps

### Phase 1: Build the DR Network
1. **Subscribe to DR Region:**
   * Navigate to **Identity & Security** > **Regions**.
   * Subscribe to your chosen DR region (e.g., `ap-hyderabad-1` or `us-phoenix-1`) and wait for it to become active.
2. **Create DR Hub VCN:**
   * Navigate to **Networking** > **Virtual Cloud Networks** > **Create VCN**.
   * **Name:** `hyd-hub-vcn` (or `phx-hub-vcn`)
   * **CIDR Block:** `10.0.2.0/24`
3. **Create Public Subnet:**
   * Create subnet inside the Hub VCN.
   * **Name:** `hyd-hub-public-subnet`
   * **CIDR:** `10.0.2.0/25` | **Type:** Public
4. **Create Private Subnet:**
   * Create subnet inside the Hub VCN.
   * **Name:** `hyd-hub-private-subnet`
   * **CIDR:** `10.0.2.128/25` | **Type:** Private

---

### Phase 2: DRG & RPC Setup
5. **Create DRG in DR Region:**
   * Navigate to **Networking** > **Dynamic Routing Gateways** > **Create DRG** (e.g., `hyd-drg`).
6. **Attach Hub VCN to DRG:**
   * Go to the DRG > **Create Attachment**.
   * Select **Attachment Type: VCN** and choose your Hub VCN. Verify status is **Attached**.
7. **Create RPC in DR Region:**
   * Go to DRG > **Remote Peering Connections** > **Create RPC** (e.g., `hyd-to-ash-rpc`). Save the RPC OCID.
8. **Create RPC in Ashburn Region:**
   * Navigate to the Ashburn DRG > **Remote Peering Connections** > **Create RPC** (e.g., `ash-to-hyd-rpc`).
9. **Establish RPC Peering:**
   * Copy the DR Region RPC OCID.
   * Navigate to the Ashburn RPC, click **Actions** > **Establish Connection**.
   * Select the DR Region, paste the Remote RPC OCID, and click **Establish Connection**.
10. **Verify RPC Status:**
    * Check both RPCs. Ensure **Peer Status = PEERED**.

---

### Phase 3: Routing & Security
11. **Configure Route Table (Ashburn):**
    * Open Hub Public Subnet Route Table in Ashburn. Add a route rule:
      * **Destination:** `10.0.2.0/24` | **Target:** DRG
12. **Configure Route Table (DR Region):**
    * Open Hub Public Subnet Route Table in the DR region. Add a route rule:
      * **Destination:** `10.0.0.0/24` | **Target:** DRG
13. **Configure Security Rules (Ashburn):**
    * Add an Ingress Rule to the Security List:
      * **Source CIDR:** `10.0.2.0/24` | **Protocol:** ICMP
14. **Configure Security Rules (DR Region):**
    * Add an Ingress Rule to the Security List:
      * **Source CIDR:** `10.0.0.0/24` | **Protocol:** ICMP

---

### Phase 4: Test & Validate
15. **Launch Test VM:**
    * Create an instance (`hyd-test-vm`) inside the DR Hub VCN and Public Subnet with a Public IP.
16. **Connectivity Validation:**
    * SSH into the Ashburn Bastion Host:
      ```bash
      ssh opc@<Ashburn-Public-IP>
      ```
    * Ping the DR VM using its Private IP:
      ```bash
      ping 10.0.2.x
      ```
    * *Expected Result:* Successful ICMP response packets (`ttl=61`).
17. **Security Validation:**
    * Temporarily remove the ICMP ingress rule from the DR Security List $\rightarrow$ Observe **100% packet loss**.
    * Re-add the ICMP rule $\rightarrow$ Observe **Successful ping**.

---

## Troubleshooting Performed
* **Issue:** Ping failed after successful RPC peering.
* **Root Cause:** The Test VM was accidentally deployed in a Spoke VCN instead of the Hub VCN.
* **Resolution:** Recreated the VM in the Hub VCN, aligned the route tables, security lists, and DRG attachments. Connectivity was restored successfully.

---

## Validation Checklist
* [ ] DR Region Subscribed
* [ ] DR Hub VCN Created
* [ ] Public Subnet Created
* [ ] Private Subnet Created
* [ ] DRG Created
* [ ] DRG Attached to VCN
* [ ] RPC Created in Ashburn
* [ ] RPC Created in DR Region
* [ ] RPC Peering Established
* [ ] Route Tables Configured
* [ ] Security Lists Configured
* [ ] Test VM Created
* [ ] Private IP Connectivity Verified
* [ ] Security Validation Performed

---

## Interview Questions & Answers

* **Q: What is RPC?**
  * **A:** Remote Peering Connection enables private communication between VCNs located in different OCI regions using Oracle's secure backbone network.
* **Q: Why use RPC instead of Public Internet?**
  * **A:** It provides secure, private, low-latency connectivity without exposing traffic or workloads to the public internet.
* **Q: What is the purpose of a DRG?**
  * **A:** A Dynamic Routing Gateway acts as a virtual router that connects VCNs to on-premises networks, remote peered VCNs, and other OCI regions.
* **Q: How did you validate inter-region connectivity?**
  * **A:** By configuring DRG routing rules, establishing RPC peering, setting appropriate ICMP security list rules, and running private IP pings between VMs across regions.