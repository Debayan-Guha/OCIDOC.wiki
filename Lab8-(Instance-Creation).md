***Note :*** **You are not renting a big empty box and then manually installing an OS inside it later. The instance is the Server. When you create the instance, the OS is already inside it and running.**

In cloud:
* Compute (CPU + RAM) = charged only when instance is RUNNING
* Storage (disk) = charged always, even if stopped

# Capacity Types
* **On-Demand Capacity :** Pay-as-you-go model. When we xtart the server, the meter starts ticking. When we stop the server, thebilling will stop. **(How much we use, we have to pay.). When instance is STOPPED, You do NOT pay for CPU or RAM. You ONLY pay for storage (boot volume / block volume).**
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

# What is Vector Lock-in?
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

# What is Shape?
It is a templates that determine the number of cpus, amount of memory and other resources allocate to  newly created instance.
# Difference between VM vs Bare Metal Machine
| Virtual Machine | Bare Metal Machine |
| :--- | :--- |
| OCI uses software (a hypervisor) to split one big powerfull machine into many smaller virtual ones. You share the physical hardware with other customers (though your data is totally isolated) | You rent the entire physical server for yourself. There is no hypervisor and no other customers sharing the "box.".  You have direct access to the raw hardware, including the physical CPU, memory, and network cards. Best For: High-performance computing (HPC), massive databases (like heavy Oracle DBs), or apps that aren't allowed to run on "virtual" hardware due to license rules. |

# Vcpu (Virtual cpu) vs Ocpu (Oracle cpu)
```
- 1 Ocpu = 2 Vcpus (for x86 architectures like Intel/AMD).
- 1 OCPU = 1 vCPU (for ARM architectures like Ampere, which don't use hyper-threading).
```
Modern processors (like Intel and AMD) use hyper-threading to run two threads per core. The reliability of Ocpu is High because it gives Dedicated core where for Vcpu is a variable because it is shared threads.

# How to create instance?
Navigate to Instances: Open the navigation menu, select Compute, and then click Instances.
Initiate Creation: Select the correct Compartment and click Create instance.
Basic Details: Enter a Name for the instance (e.g., App-Server-01).
Placement: Choose an Availability Domain (AD) where the instance will run.
Image and Shape:
Image: Choose an operating system (e.g., Oracle Linux, Ubuntu, or Windows).
Shape: Select the CPU and memory configuration (e.g., a flexible shape like VM.Standard.E4.Flex).
Networking:
Select your VCN and Subnet.
(Optional) Check Assign a public IPv4 address if you need to access it from the internet.
Add SSH Keys (Linux): Upload your public key, paste it, or select Generate a key pair for me to download new keys immediately.
Boot Volume: (Optional) Customize the storage size or use the default.
Create: Click Create. The instance will show a "Provisioning" status for several minutes before turning green ("Running").
