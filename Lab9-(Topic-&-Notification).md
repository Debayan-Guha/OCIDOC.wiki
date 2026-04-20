# Topic
A Topic is a pub/sub channel that decouples message senders from receivers. It's great for alerts, notifications, and event-driven architectures.

In reallife , 3 Types of Notification Topic can be possible (Assumption) : 
- **monitoring-team :** receive all alerts.
- **management-team :** receive critical alerts.
- **application-team :** receive application level alerts.

---

## Supported Subscriber Types in OCI
When you create a Topic, you can add subscribers that receive messages:

| Subscriber Type        | Use Case                                      |
|----------------------|----------------------------------------------|
| Email               | Send alerts to people                        |
| HTTPS (URL)         | Call your webhook or API                     |
| Slack (via webhook) | Send notifications to team chat              |
| PagerDuty           | On-call alerting and incident response       |
| Oracle Functions    | Trigger serverless code execution            |
| Streaming           | Send messages to OCI Streaming for processing|

---

## Alarm vs Event in OCI

| Feature        | Alarm (Based on Numbers)                                                                 | Event (Based on Actions)                                                                 |
|---------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Definition    | An alarm watches metrics (numbers) over a period of time. It only triggers when a specific "limit" or "threshold" is crossed. | An event is a point-in-time notification that something specific happened or changed. It doesn't care about percentages or time; it just cares that an action occurred. |
| How it thinks | "Is the CPU higher than 80% for more than 5 minutes?"                                    | "Did a user just click 'Delete' on a server?" or "Did a backup just finish?"             |
| The State     | It has a state (OK, Firing, or Reset). It stays "ON" as long as the problem exists.      | It’s a one-time message. It happens once and it's over.                                  |
| Example       | Your server is running too hot (High CPU).                                               | Someone created a new VCN, or a server was turned off.                                   |

***Summary:*** **Use an Alarm to monitor health (is it working well?). Use an Event to monitor activity (what did someone do?).**

---

## Topic Placement Strategy in OCI

By placing topics at the Root or Parent level, you create a "Single Source of Truth." Here is why that works well and when you might want to adjust it:

* **Advantages of Root/Parent Level Topics**

  - **Centralized Oversight:** A single "Cloud Operations" or "SRE" team can manage and monitor all alerts across different projects from one place.

  - **Policy Simplicity:** You only need to write one IAM policy at the root level to give your monitoring team access, rather than repeating policies for every sub-compartment.

  - **Consistency:** It ensures that all sub-projects follow the same notification standards (e.g., all critical alerts go to the same PagerDuty or global Slack channel).

* **When to use Child Level Topics**

  While root is great for global alerts, child levels are better for Project-Specific needs:

  - **Autonomy:** If a specific Dev team needs to create their own custom alerts without waiting for a central team to approve them.

  - **Cost Tracking:** If you need to see exactly how much a specific department is spending on SMS or email notifications.

* **Recommended Structure**

  Most organizations use a Hybrid model:

  - **Parent Level:** Create a topic called `Global-Critical-Alerts` for system-wide failures.

  - **Child Level:** Create a topic called `ProjectA-Dev-Notifications` for daily updates that only that specific team cares about.

---

## How to create Topic
* **Step 1:** Select Burger Menu > Developer Services > Notifications
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/11040338-e663-4aba-8695-f46287b8c0f2" />

* **Step 2:** Click Create Topic.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/19e2ed20-f749-45f4-955e-22f1b2921acf" />

* **Step 3:** We have selected Compartment as Root level (As this is SHA account we are assuming this compartment as root )  so that we can get Notifications of all the Application level.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/84aa1716-def8-4d68-a340-1a4338ce6e0f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/421ae166-474f-44b1-aad3-18478f3a0ea8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8a716fb7-7672-4bb3-9dd7-c9c30a8d3125" />

* **Step 4:** Click your new Topic name.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a7fa4a1b-e832-4393-928a-e7ed477e8c5c" />

* **Step 5:** Click Create Subscription. Then you have to confirm the subscription (An email we send to that email-Id) .
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/09feaccb-7cf4-4bc9-a13e-167c88bebf58" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4348c617-62e0-45e9-8712-bcaf6ac7ba8c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/04eef198-5cef-4b01-991d-5fed872b9db0" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4f289772-1e08-4e4a-91e2-c09783a4dcb1" />


