# Topic
A Topic is a pub/sub channel that decouples message senders from receivers. It's great for alerts, notifications, and event-driven architectures.

In reallife , 3 Types of Notification Topic can be possible (Assumption) : 
- **monitoring-team :** receive all alerts.
- **management-team :** receive critical alerts.
- **application-team :** receive application level alerts.

---
# Topic Hierarchy in OCI

* **Topic :** The central Hub. It collects everything and sends it out.

* **The 2 Sources :**

  - **Monitoring :** Gives you an Alarm (based on a threshold/number).
  - **Event :** Gives you an Alert (based on an action/change).

* **Key Idea**

  - Both "flows" feed into the Topic so you get notified in one place.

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

## **Topic Scope Rules (OCI)**

  * **A child-level topic CANNOT receive alarms or events from:**

    - ❌ The parent compartment  
    - ❌ Other sibling child compartments  

  * **A child-level topic can ONLY receive from:**

    - ✅ The same compartment where the topic resides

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
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/53f618a9-4921-421a-be20-0e428419f9cc" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/83c4aaa1-c62a-47ed-8504-da87702f15e8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3af2b848-f63c-407a-99e0-9571f23cd368" />

* **Step 4:** Click your new Topic name.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fafd8804-fba6-4ce0-b414-6c7dc5af977d" />

* **Step 5:** Click Create Subscription. Then you have to confirm the subscription (An email we send to that email-Id) .
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7d1a4f88-cef1-46be-add7-97609a47240b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e2d68c40-b304-4bd4-be79-6b1fc2745457" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e259091d-c78f-44c8-aee2-9a5b07031551" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/39c13ba7-3d31-45d2-8b88-b99a73a3908c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/66d4df47-dec6-4d58-8fc0-718d8d9c00f1" />


