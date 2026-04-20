# Monitoring(Alarm) vs Event in OCI

| Feature        | Alarm (Based on Numbers)                                                                 | Event (Based on Actions)                                                                 |
|---------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Definition    | An alarm watches metrics (numbers) over a period of time. It only triggers when a specific "limit" or "threshold" is crossed. | An event is a point-in-time notification that something specific happened or changed. It doesn't care about percentages or time; it just cares that an action occurred. |
| How it thinks | "Is the CPU higher than 80% for more than 5 minutes?"                                    | "Did a user just click 'Delete' on a server?" or "Did a backup just finish?"             |
| The State     | It has a state (OK, Firing, or Reset). It stays "ON" as long as the problem exists.      | It’s a one-time message. It happens once and it's over.                                  |
| Example       | Your server is running too hot (High CPU).                                               | Someone created a new VCN, or a server was turned off.                                   |

***Summary:*** **Use an Alarm to monitor health (is it working well?). Use an Event to monitor activity (what did someone do?).**

---

# How to create alarm (Monitoring)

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
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0fd3bacf-8456-44fe-a0bd-7c8a6c1b2344" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1db0d013-0a9c-4114-b44b-905c0ec77695" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/eb990b90-1b9d-415c-8032-2a9f666041cf" />

