# **OCI VM Monitoring: Agentless vs. Agent-Based**

To monitor a Compute instance, Oracle Cloud Infrastructure (OCI) uses two distinct approaches. The "best" choice depends on whether you need to see inside the Operating System (OS) or just monitor the infrastructure.

* **1. Agentless Monitoring (Infrastructure Level)**

  * **How it works:** Data is collected directly by the Hypervisor (the physical host) from outside the VM.
  * **Namespace:** oci_vmi_resource_utilization or oci_compute
  * **Metrics:** Primarily CPU Utilization, Disk I/O, and Network throughput.
  * **Key Advantage:** It works even if the OS is frozen, the VM is booting, or no agent software is installed.
  * **Limitation:** It cannot accurately see internal Memory (RAM) usage.

* **2. Agent-Based Monitoring (OS Level)**

  * **How it works:** Requires the Oracle Cloud Agent software to be "Enabled" and "Running" inside the VM (Linux or Windows).
  * **Namespace:** oci_compute_agent
  * **Metrics:** Memory (RAM) Utilization, internal Disk Space, and detailed process metrics.
  * **Key Advantage:** Provides the most accurate data for Performance Tuning and capacity planning.
  * **Limitation:** If the agent service stops or the OS crashes, the metrics will stop reporting ("Stale data").

* **Best Practice for Alarms**

  * **For CPU:** Use Agentless (oci_vmi) for maximum reliability (it alerts even if the OS fails).
  * **For RAM:** Use Agent-Based (oci_compute_agent) because it is the only way to get true memory visibility.
  * **Setup:** Always create separate alarms for each metric to set specific thresholds (e.g., 80% for CPU, 90% for RAM).
---

# Monitoring(Alarm) vs Event in OCI

| Feature        | Alarm (Based on Numbers)                                                                 | Event (Based on Actions)                                                                 |
|---------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Definition    | An alarm watches metrics (numbers) over a period of time. It only triggers when a specific "limit" or "threshold" is crossed. | An event is a point-in-time notification that something specific happened or changed. It doesn't care about percentages or time; it just cares that an action occurred. |
| How it thinks | "Is the CPU higher than 80% for more than 5 minutes?"                                    | "Did a user just click 'Delete' on a server?" or "Did a backup just finish?"             |
| The State     | It has a state (OK, Firing, or Reset). It stays "ON" as long as the problem exists.      | It’s a one-time message. It happens once and it's over.                                  |
| Example       | Your server is running too hot (High CPU).                                               | Someone created a new VCN, or a server was turned off.                                   |

***Summary:*** **Use an Alarm to monitor health (is it working well?). Use an Event to monitor activity (what did someone do?).**

---
# **Ways to Create Alarms**

Creating alarms in OCI can be done from two different starting points. Both methods result in the same outcome, but they offer different levels of convenience.

* **Method 1: From the "Alarm Definitions" Page (Manual)**

  * **Description:** This is what you showed in your screenshot. You go to Observability & Management > Monitoring > Alarm Definitions.
  * **How it works:** You start with a blank template and must manually select the Compartment, the Namespace (like oci_vmi), and the Metric Name.
  * **The Resource ID:** You have to manually find and paste the OCID of your VM into the resourceId dimension field.
  * **Best for:** Creating complex alarms or alarms that monitor multiple VMs at once (by leaving the resourceId blank).

* **Method 2: From the "VM Metrics" Chart (Shortcut)**

  * **Description:** You go to your Compute Instance Details, scroll down to Metrics, and click "Create Alarm on this Query" directly from a graph.
  * **How it works:** OCI "pre-fills" the form for you by automatically inserting the correct Namespace, Metric Name, and the resourceId of that specific VM.
  * **The Result:** It opens the exact same "Alarm Definition" page you saw before, but with the IDs already filled in.
  * **Best for:** Quickly creating an alarm for a single specific instance without copy-pasting long ID strings.

* **Key Summary Points**

  * **No Duplicate Sync:** If you create an alarm using Method 2, it becomes a new, separate alarm and will not show your previous alarms.
  * **One Source of Truth:** Regardless of how you create them, all active alarms live in the Alarm Definitions list.
  * **Functionality:** Both methods will work for your VM CPU as long as the resourceId matches.
  * **Testing Tip:** For lab purposes, always check your Interval. If it's set to 15 minutes, your alarm will be very slow to respond. Change it to 1 minute for instant results.


---

# How to create alarm (Monitoring) (Cpu Performance Monitoring)

* **step 1:** Click burger menu. Go to Observability & Management > Monitoring > Alarm Definitions.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/888a7e29-685f-44f9-ae18-002f187980af" />

* **step 2:** Click Create Alarm.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/580f3cfd-813b-4d87-a3d4-7b392c431c0e" />

* **Step 3:** Configure Metric Description 
 
  * **Compartment :** The location where your VM or resource exists.
  * **Metric namespace :** The service to which the metric belongs.
  * **Resource group (Optional) :** A smaller grouping of resources inside the compartment.
  * **Metric name :** The specific metric you want to monitor.
  * **Interval :** The frequency at which OCI checks/evaluates the metric.

  * **Metric namespace is not showing because of 2 reasons:**

    * You have selected the compartment, but no Compute Instance (server) exists inside it yet.  
      OCI only shows namespaces when there are active resources to generate metrics.

    * Even if a server exists, it must send metrics to the Monitoring service.  
      Ensure the **Oracle Cloud Agent → Compute Instance Monitoring plugin** is:
      - Enabled  
      - Status: Running

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d137f60d-1a45-40d0-a097-c90c2a64b6b7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1f7b1843-a968-4636-bbe8-2e81e818ba7c" />

* **Step 4:** Configure Metric Dimensions

  * **Definition:**
    - Metric Dimensions are key-pair filters used to narrow down a broad metric (like CpuUtilization) to a specific resource or group of resources.  
    - Without dimensions, an alarm evaluates the aggregate data of every resource in the compartment.

  * **1. Dimension Name (The "Key")**
    - This defines the attribute you are using to filter.

    - **resourceId:** Used to target a single, specific resource using its unique OCID. (This is what you have selected in your image).  
    - **resourceDisplayName:** Used to filter by the name you gave the resource (e.g., amazon_vm_prod).  
    - **availabilityDomain:** Used to monitor all resources within a specific AD (e.g., AD-1).

  * **2. Dimension Value (The "Value")**
    - This is the specific identifier for the key chosen above.

    - If your Name is **resourceId**, the Value must be the full OCID string (e.g., ocid1.instance.oc1...).  
    - If your Name is **availabilityDomain**, the Value would be the specific AD name.

  * **3. Key Features**

    - **Filtering:** Allows you to create high-priority alarms for specific "Production" instances while ignoring "Dev" instances in the same compartment.  

    - **Aggregation:** Checking the "Aggregate metric streams" box combines data from multiple resources into one single average or sum.  

    - **Multiple Dimensions:** You can click "+ Additional dimension" to add more filters (e.g., filter by resourceId AND faultDomain) to be even more specific.

  * **Summary for your records:**
    - Think of the Metric Namespace as the "folder," the Metric Name as the "file," and the Dimension as the "specific line" in that file you want to watch.
  * **If we don't fill anything (Metric Dimensions):**

    - The alarm will apply to **all resources** in the selected compartment.

    - It will evaluate the **combined (aggregate) data** instead of a specific instance.

    - You cannot target a **single VM or specific resource**.

    - Useful when:
      - You want a **global alert** (e.g., overall CPU usage across all instances)
      - You are monitoring **entire environment health**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b0a6cf97-f284-4c52-bf25-7790dac6cf8c" />


* **Step 5:** Configure Trigger Rule

  * **Trigger rule 1**
    - The base condition for putting the alarm in the firing state.

  * **Operator :** Defines the condition to compare the metric.
   * **Value :** The threshold number for the metric. 
  * **Trigger delay minutes :** Time the condition must stay true before the alarm triggers.
  * **Alarm severity :** Defines how critical the alert is.

  * **Alarm body (Optional) :** Custom message included in the alert notification.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5ac06028-4ecf-4092-8649-e6822a382858" />

* **Step 6:** Define Alarm Notifications

  * **Destination :** The target where the alarm notification will be sent.
  * **Destination service :** The service used to deliver the notification.
  * **Compartment :** The location where the notification topic exists.
  * **Topic :** The specific notification channel that will receive the alert.
  * **Notification subject (Optional) :** Custom subject line for the alert message.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fd41c226-d7fd-47c2-9282-8fbf0884f9c8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1db0d013-0a9c-4114-b44b-905c0ec77695" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/22be55e9-c09b-40c2-af9a-29136adb5634" />

---

# Creating alarm (Performance Monitoring for **memory of instance**)
 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bc7b6433-e795-4d57-8f64-cda156c9b05e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2b92d64f-ced1-45eb-b0f2-71c7b05b8219" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dd7500ef-0f56-46a3-a5a0-1c8b26905377" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9b73ead5-2e08-4fe1-aa6f-4503e96de4ea" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d5271ca5-2009-453c-8967-037850135d78" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2e0bdd72-1d05-4f77-8f41-b5dac8359cba" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/91d104ed-5a36-4cfc-bd71-9d1d4cf20aed" />


---

# Alarm Demo Email
[Gmail - Alarm_ OK_TO_FIRING _ CRITICAL _ This notification is for High Cpu Utilization. _ 2026-04-29T15_34_00Z.pdf](https://github.com/user-attachments/files/27208450/Gmail.-.Alarm_.OK_TO_FIRING._.CRITICAL._.This.notification.is.for.High.Cpu.Utilization._.2026-04-29T15_34_00Z.pdf)

* By default, OCI Alarms follow a "State Change" rule. They notify you when the alarm moves from OK → Firing. Once it is already "Firing," OCI assumes you know about the problem and stops emailing you to avoid spamming your inbox.

* If you want to receive notifications at regular intervals while the CPU is still high, you need to edit the alarm:
  * Click Edit Alarm.
  * Go to the Notifications section.
  * Find Repeat notification.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/777c583c-28c9-4048-b0b3-f39e9efa32dc" />

[Gmail - Alarm_ REPEAT _ CRITICAL _ This notification is for High Cpu Utilization. _ 2026-04-29T15_51_00Z.pdf](https://github.com/user-attachments/files/27208889/Gmail.-.Alarm_.REPEAT._.CRITICAL._.This.notification.is.for.High.Cpu.Utilization._.2026-04-29T15_51_00Z.pdf)
