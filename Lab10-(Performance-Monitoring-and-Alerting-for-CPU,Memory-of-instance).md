# Monitoring(Alarm) vs Event in OCI

| Feature        | Alarm (Based on Numbers)                                                                 | Event (Based on Actions)                                                                 |
|---------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Definition    | An alarm watches metrics (numbers) over a period of time. It only triggers when a specific "limit" or "threshold" is crossed. | An event is a point-in-time notification that something specific happened or changed. It doesn't care about percentages or time; it just cares that an action occurred. |
| How it thinks | "Is the CPU higher than 80% for more than 5 minutes?"                                    | "Did a user just click 'Delete' on a server?" or "Did a backup just finish?"             |
| The State     | It has a state (OK, Firing, or Reset). It stays "ON" as long as the problem exists.      | It’s a one-time message. It happens once and it's over.                                  |
| Example       | Your server is running too hot (High CPU).                                               | Someone created a new VCN, or a server was turned off.                                   |

***Summary:*** **Use an Alarm to monitor health (is it working well?). Use an Event to monitor activity (what did someone do?).**

---

# How to create alarm

* **step 1:** Click burger menu. Go to Observability & Management > Monitoring > Alarm Definitions.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/888a7e29-685f-44f9-ae18-002f187980af" />

* **step 2:** Click Create Alarm.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/580f3cfd-813b-4d87-a3d4-7b392c431c0e" />

* **Step 3:** Configure Metric Description 
 
  * **Compartment :** The location where your VM or resource exists.
  * **Metric namespace :** The service to which the metric belongs.
  * **Resource group (Optional) :** A smaller grouping of resources inside the compartment.
  * **Metric name :** The specific metric you want to monitor.

  * **Metric namespace is not showing because of 2 reasons:**

    * You have selected the compartment, but no Compute Instance (server) exists inside it yet.  
      OCI only shows namespaces when there are active resources to generate metrics.

    * Even if a server exists, it must send metrics to the Monitoring service.  
      Ensure the **Oracle Cloud Agent → Compute Instance Monitoring plugin** is:
      - Enabled  
      - Status: Running

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d137f60d-1a45-40d0-a097-c90c2a64b6b7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1f7b1843-a968-4636-bbe8-2e81e818ba7c" />


