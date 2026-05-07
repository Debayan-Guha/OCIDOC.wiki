# What is Anouncement

While OCI Notifications and Announcements both keep you informed, they serve different purposes: Notifications are for things you build and monitor (like your servers), while Announcements are for things Oracle manages (like the data center itself).

---

# OCI Notifications vs. Announcements

| Feature | OCI Notifications | OCI Announcements |
|---|---|---|
| Source | You (Events, Alarms, Apps) | Oracle (Service Teams) |
| Focus | Your specific resources (e.g., "CPU is high" or "Disk full") | The cloud platform (e.g., "Planned maintenance" or "Region outage") |
| Typical Alerts | Monitoring alarms, Event rules | Service updates, outages, required security patches |
| Recipient | Subscribed users/apps via a Topic | Tenancy admins (by default) or customized subscribers |

---

# What Announcements Do

The Announcements service acts as a specialized communication channel from Oracle to you. It ensures you don't miss critical changes to the underlying infrastructure:

- **Maintenance Warnings:** Provides advanced notice (usually 14 days) for maintenance that might affect your compute instances.
- **Actionable Tasks:** Flags issues where you must take action, such as updating a security certificate or moving a resource.
- **Incident Reports:** Notifies you of active service outages or performance degradation in your region.
- **Centralized History:** Keeps a record of past alerts in the console (accessible via the bell icon) so you can audit what happened during a specific window.

---

# How to create Anouncement

* **step 1:** Open the OCI menu and go to Governance & Administration -> Tenancy Management -> Announcements.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3d7bb2e8-1f94-4275-b33b-bba60d199a1a" />

* **step 2:** Click on Announcement Subscriptions in the left-hand menu under Resources.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a16c8972-4bbb-4aa1-bc18-1ee405ce2e66" />

* **step 3:** Click Create Announcement Subscription.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/557ffe26-aef7-4a11-ab6a-e28a08d62b28" />

* **step 4:** Enter a Name and select the Compartment where the subscription will reside.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/98199071-270f-4b03-8b65-a8ef055ed28b" />

* **step 5:** Under Notification Topic, choose an existing Topic or click Create Topic to define where the alerts will be sent.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cdfa6c4d-be2f-4e7f-bf4f-89ab3ab12fc5" />

* **step 6:** Click Create to save your subscription and start receiving alerts.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d082d471-db9b-4958-90e8-d4f05b757c9b" />






