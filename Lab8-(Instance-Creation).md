***Note :*** **You are not renting a big empty box and then manually installing an OS inside it later. The instance is the Server. When you create the instance, the OS is already inside it and running.**

In cloud:
* Compute (CPU + RAM) = charged only when instance is RUNNING
* Storage (disk) = charged always, even if stopped

# Capacity Types
* **On-Demand Capacity :** Pay-as-you-go model. When we start the server, the meter starts ticking. When we stop the server, the billing will stop. **(How much we use, we have to pay.). When instance is STOPPED, You do NOT pay for CPU or RAM. You ONLY pay for storage (boot volume / block volume).**
>**Problem :** It offers maximum flexibility(no long term commitment) but doesnot guarantee that capacity will be available when you launch large workloads. If a specific AD is out of capacity for a shape, your instance wouldnot start.

```
When you stop an instance:
- OCI releases the compute capacity (CPU + RAM)
- That 8 GB RAM is no longer reserved for you
So when you try to start again:
- OCI tries to allocate fresh CPU + RAM
- If capacity is full in that AD/shape → ❌ you may get “Out of capacity” error
```

* **Capacity Reservation :** This allows you to physically reserve compute capacity in a specific AD for future use. You are making a commitment to pay for that capacity (at a discount) whether you use it every second or not.
> **How it works :** You create a Capacity Reservation, then launch instances into that reservation. When you terminate an instance, the capacity is returned to the reservation pool for reuse.

* **Preemptible Capacity :** Preemptible instances runs on available spare compute power but can be taken away (terminated) by OCI at any moment if the capacity is needed for on-Demand customers.
> * **Cost :** upto 50% cheaper than on-Demand.
> * **Limitation :** Preemptible instances provide full server access like normal VMs, but they are unreliable because they can be terminated anytime by OCI. Users can also terminate them manually, but they cannot be stopped or rebooted.

* **Dedicated Capacity (Dedicated Virtual Machine Host) :** With on-Demand and reserved, your VM runs on a physical server shared with other customers. Dedicated Capacity gives you a single-tenant physical server to hst your owm VMs.
> **Problem :** You get the highest level of isolation and control over the hardware ; but you pay for the entire host, which is more expensive than standard VMs.

***Note :*** **You cannot select multiple ADs for a single instance because one server cannot be in 2 places. To distribute a workload across multiple ADs or FDs, you need to use Instance pools (with multiple placement config blocks) or OKE clusters.** 

# What is Vendor Lock-in?
It is when a customer becomes dependent on a single cloud providers products or services and cannot easily switch to another provider without significant cost, effort or technical disruption. Using native services(a service that build specifically and exclusively by that cloud provider (like oracle, AWS) to run on their own hardware) gives you better performance, features and integation by makes leaving harder).

# What is T-shirt sizing?
A simple way cloud providers group Shapes into categories so you can choose the right power level without overthinking the technical specs. 
Instead of looking at raw numbers (like "2.4GHz 4-core 16GB RAM"), you look at sizes like Small, Medium, or Large.

**Examples**
  * X-Small / Small: Low CPU and RAM. Good for basic web servers or "jump boxes."
  * Medium: Balanced CPU and RAM. Good for most standard applications.
  * Large / X-Large: High CPU and massive RAM. Used for heavy databases or big data processing. 

***Note :*** **We have to choose version like linux, oracle linux always (current version-1) version due to no bugs/minimum bugs.**

# Difference between Oracle linux vs Oracle Autonomous Linux

| Feature | Oracle Linux | Oracle Autonomous Linux |
| :--- | :--- | :--- |
| **Management** | **Manual:** You decide when to patch and update. | **Autonomous:** OCI handles daily patching and updates for you. |
| **Patching** | Usually requires a reboot for kernel updates. | **Zero-Downtime:** Uses Ksplice to patch the kernel while it's running. |
| **Location** | Can run anywhere (On-premise, AWS, Azure, OCI). | Runs exclusively on Oracle Cloud Infrastructure (OCI). |
| **Automation** | Basic tools available for you to use. | Includes self-tuning and automatic fault detection using ML. |

---
# What is Shape?

It is a template that determines the number of CPUs, amount of memory, and other resources allocated to a newly created instance.

* **Compute Shapes in OCI**

  * **Flex Shapes (The Modern Standard)**

    - **Upgradable / Scalable**  
      You can change the number of OCPUs or the amount of Memory (RAM) independently without deleting the instance.

    - **Precision**  
      If your app needs exactly 3 OCPUs and 22 GB of RAM, you can configure it exactly that way.  
      You only pay for what you use.

    - **Example**  
      `VM.Standard.E4.Flex`

  * **Non-Flex Shapes (Legacy / Fixed)**

    - **Fixed Ratio**  
      These come in predefined sizes (like Small, Medium, Large).  
      If you need more RAM, you are forced to increase CPUs as well.

    - **Non-Upgradable (Rigid)**  
      To upgrade, you typically need to switch to a larger fixed shape, which may give more resources than required.

    - **Example**  
      `VM.Standard2.1` (Always 1 OCPU and 15 GB RAM)
---

# Difference between VM vs Bare Metal Machine
| Virtual Machine | Bare Metal Machine |
| :--- | :--- |
| OCI uses software (a hypervisor) to split one big powerfull machine into many smaller virtual ones. You share the physical hardware with other customers (though your data is totally isolated) | You rent the entire physical server for yourself. There is no hypervisor and no other customers sharing the "box.".  You have direct access to the raw hardware, including the physical CPU, memory, and network cards. Best For: High-performance computing (HPC), massive databases (like heavy Oracle DBs), or apps that aren't allowed to run on "virtual" hardware due to license rules. |

# Vcpu (Virtual cpu) vs Ocpu (Oracle cpu)
```
- 1 Ocpu = 2 Vcpus (2 threads) (for x86 architectures like Intel/AMD).
- 1 OCPU = 1 vCPU (1 thread) (for ARM architectures like Ampere, which don't use hyper-threading).
```
Modern processors (like Intel and AMD) use hyper-threading to run two threads per core. The reliability of Ocpu is High because it gives Dedicated core where for Vcpu is a variable because it is shared threads.

# How to create instance

* **Step 1:** Open the navigation menu, select Compute, and then click Instances.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/15913110-3b52-4714-81dc-0cd8abb67f72" />

* **Step 2:** Select the correct Compartment and click Create instance.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/edc21793-9ade-47fb-9a23-331270cc1e13" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2b80f7d0-18ca-4ad0-ab5c-f9331b128588" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bcfdf100-a512-4104-84c7-e92ae9b73b2a" />

* **Step 3:** For now leave the FD , Let Oracle choose the best FD by default
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/92605a83-ebcb-434f-9741-c77836725cd2" />

* **Step 4:** Select the image
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c3d0c3c9-31a2-48a4-a9d4-1816e7166845" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/90a5668b-58ca-414b-ae71-6ba40299ffee" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/020b5f51-ea9a-42da-9bcc-6332e2e821be" />

* **Step 5:** Select the Shape.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ed997424-f893-4f98-8a2d-7cd49987f8ad" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2d22b4d0-7ec3-437f-a433-6c0cc042411f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8662ec33-0b5b-4700-9297-bbc7e935bfd2" />

* **Step 6:** Nothing to do in the security
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/99fcbc14-36ee-447c-bdee-5a45ae86048d" />

* **Step 7:** Select your VCN and Subnet. Check Assign a public IPv4 address if you need to access it from the internet.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0f370ac7-71f1-4352-adc8-011cad7c14f9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e7b9f223-83e0-42a5-bf38-cde7857f420c" />

* **Step 8:** Add SSH Keys (Linux): Upload your public key, paste it, or select Generate a key pair for me to download new keys immediately.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b8e25f28-75fe-460e-ab3b-91a2733ee9dc" />

* **Step 9: Customize Storage**

  - Set the **Boot Volume Size** to **100 GB**  
    This is the recommended size provided by Oracle.

  * **Understanding VPU (Volume Performance Units)**

    - In OCI, **VPU** is a setting that controls the **speed (IOPS and throughput)** of your disk without changing its size.

    - **Think of it like this:**

      - **Size (GB)**  
        This is the capacity of your storage.  
        Example: 100 GB means you have enough space to store data.

      - **VPU (Performance)**  
        This is the "speed" or "power" of the disk.  
        It determines how fast your instance can read and write data.

    - **Your Configuration**

      - **10 VPU selected**  
        This is the standard for a boot volume.

      - Provides approximately **6,000 IOPS**, which is sufficient for:
        - Fast OS boot
        - Smooth running of services (like your VM applications)

    - **Key Idea**

      - **Size (100 GB)** → How much data you can store  
      - **VPU (10)** → How fast data moves between disk and CPU


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/821573be-5fff-4a6d-9cb8-bb32a009286a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8d277667-23bd-4cac-bb8f-1f03506ef3c0" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c963badf-d5c4-47a4-8bc3-fec07ae6e8f6" />

* **Step 10:** Click Create. The instance will show a "Provisioning" status for several minutes before turning green ("Running").
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8411d359-bafd-406c-8cae-ca9437d944ff" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f4c04454-662b-40ca-8c63-a1b9fb387b34" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ceb2bfd8-ca69-419b-ada9-8f8f70303793" />

---

# How to connect instance from laptop terminal

* **Step 1:** **Secure the Key Downloaded Private Key.** Set restrictive permissions (only needs to be done once per key):
```
chmod 400 full-path-of-private-key/your-key-name.key

```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a4c0df6f-df47-4160-9343-cda8b91a86c2" />

* **Step 2:** **Initiate Connection.** Use the SSH command with the -i (identity) flag:
```
ssh -i full-path-of-private-key/your-key-name.key username@ip-address
```
<img width="1186" height="281" alt="image" src="https://github.com/user-attachments/assets/0b5a1e66-4864-4f51-9108-9652feb0f99e" />


