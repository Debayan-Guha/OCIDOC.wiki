# Block Volume vs Object Storage

```
OCI STORAGE SERVICES:

┌─────────────────────────┐     ┌─────────────────────────┐
│   BLOCK VOLUME          │     │   OBJECT STORAGE        │
│                         │     │   (Buckets)             │
├─────────────────────────┤     ├─────────────────────────┤
│ Attached to compute     │     │ Standalone / Direct     │
│ instance                │     │                         │
│                         │     │                         │
│ Acts like a hard drive  │     │ Acts like a web-based   │
│ (disk)                  │     │ file storage            │
│                         │     │                         │
│ Needs formatting +      │     │ Access via API, SDK,    │
│ mounting                │     │ or CLI                  │
│                         │     │                         │
│ Must be attached to     │     │ NO attachment needed    │
│ a VM                    │     │                         │
│                         │     │                         │
│ Example: /dev/sdb       │     │ Example: my-bucket      │
└─────────────────────────┘     └─────────────────────────┘
```

# Block Volume vs Object Storage

| Feature | Block Volume | Object Storage |
|---|---|---|
| **Storage Type** | **Block-level storage** | **Object-based storage** |
| **What it provides** | Provides a **virtual disk** to a Compute instance | Provides **object storage** through buckets |
| **Attachment** | Can be **attached to OCI Compute instances** | Not attached as a normal disk |
| **Access Method** | Accessed by the **operating system as a disk/filesystem** | Accessed through **OCI Console, CLI, API, or SDKs** |
| **Data Organization** | Data is stored in **blocks** and managed through a filesystem | Data is stored as **objects inside buckets** |
| **Persistence** | Persistent storage independent of the Compute instance | Persistent storage independent of Compute instances |
| **Performance** | Designed for **low-latency and high I/O workloads** | Designed for **large-scale object storage and retrieval** |
| **Scalability** | Volume size can be increased as required | Designed to scale to **very large amounts of data** |
| **Sharing** | Primarily used as storage for Compute instances; attachment options depend on the volume type | Multiple applications/services can access objects through APIs and permissions |
| **Typical Use Cases** | **OS disks, application data, databases, filesystem storage** | **Backups, images, videos, logs, archives, static files** |
| **Example** | Attach a **100 GB Block Volume** to a Compute instance and mount it as `/data` | Upload `backup.sql`, `image.png`, or `app.log` to an Object Storage bucket |
| **Simple Analogy** | **Hard disk / SSD** attached to a server | **Cloud file/object repository** |


---

# How to create Bucket and upload 

* **step 1:** Open the OCI menu and go to Storage -> Object Storage & Archive Storage -> Buckets.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/407ea74a-1a4a-49b7-a461-208405967313" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a7c8ed8c-ef11-40da-8dc4-8d3d6c60c05e" />

* **step 2:** Select the correct Compartment from the list on the left side.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9a2c0bef-b2ca-44b7-8cdd-e04ae35504df" />

* **step 3:** Click Create Bucket.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0a9130eb-495b-41e6-82d9-60aa68e67702" />

* **step 4:** Enter a Bucket Name and choose your Storage Tier.
  * Storage Tiers Comparison

| Feature                         | Standard Tier (Default for most buckets) | Archive Tier                          |
|---------------------------------|------------------------------------------|---------------------------------------|
| Best for                        | Frequently accessed ("hot") data         | Rarely accessed, long-term ("cold") data |
| Storage Cost                    | Highest cost                             | Lowest cost                           |
| Access Speed                    | Immediate                                | Must be restored first (takes up to 1 hour) |
| Minimum Retention               | None                                     | 90 days                               |
| Can the bucket contain mixed tiers? | Yes (Standard, Infrequent, Archive)   | No (Archive only)                     |
| Default Storage Tier            | Standard                                 | Archive (must be selected at creation) |

> **Minimum Retention** means: The minimum time you must keep the data stored before you can delete it or change its tier without penalty.
> - If a storage tier has **Minimum Retention = 90 days**
> - You are expected to keep the data for **at least 90 days**
> - If you delete or move it earlier:
> - ❗ You may still be **charged for the full 90 days**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/165240b0-0843-4f7d-91d7-9eadaf7aeacb" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d72a8e37-d800-4f3e-ad30-143212b7b73b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a21fcd88-8670-483a-8f86-403304805494" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3618aacc-bece-4b2e-a70f-deb9ae4c227c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/56863e26-494c-415b-a5bf-a4a59ef81ea4" />


* **step 5:** In the Objects , select your files by clicking the select files link or by dragging and dropping them.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1a57cd38-b0da-4027-adfd-ee18213ee280" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/664e5731-935f-4627-8a00-8912a25d2f3b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4c994e59-03b9-4354-b988-439f8d0a0eb7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7ed8ece4-997d-480b-b691-dec4b4a88ba9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0a8bc479-4d87-4f04-94d3-e105bbb6d65d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4c2e6a93-5b48-4b33-97d6-cba32177f2a5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/39c6fa4c-1631-4aea-9b76-fc54028cd212" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4d6b4a93-ae62-4173-8be3-2cb850803bdd" />

---

# How to give PAR request

* **step 1:** select your bucket.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/45bf3f9c-a439-426e-b16d-ab15f2b660da" />

* **step 2:** click Management under Resources and click create Pre-Authenticated Request.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/611349b3-80ba-413a-b8e1-279334a601f7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cda844c8-3382-477a-a6d5-4d7bfe732915" />

* **step 3:** Choose the Access Type and the Permitted Actions.
  * **Object Name :** It should be exactly same as the object uploaded.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/64fb89e1-9d29-4e96-b954-9da2a88b1a54" />

* **step 4:** After clicking on Create Pre-Authenticated Request, Copy the URL immediately from the dialog box, as it will not be shown again after you close it.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/673f99fe-7cf8-44fc-976d-8f6c1d18f6cd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a51365a0-b0d8-4278-99d2-bfebfef86856" />





---

# How to create Lifecycle policy rules

```
Lifecycle Policy Rules are used to automatically manage objects over time—for example, deleting old data or moving it to lower‑cost storage without manual intervention.
- Move to archive (for long-term, cheaper storage)
- Delete (to free up space)
- Move to infrequent access (if you don’t use the file often)
```

* **step 1:** Open the OCI menu and go to Storage -> Object Storage & Archive Storage -> Buckets and select your bucket.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/45bf3f9c-a439-426e-b16d-ab15f2b660da" />

* **step 2:** click Lifecycle Management Policy under Resources and click Create Rule.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c165c3f8-d556-49ae-8021-afacde2b21e9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a93cebb6-f5a7-4fce-8185-dcd22b8952c8" />

* **step 3:** Select the Target Action and set the Number of Days after creation for the action to occur.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f1e23890-c26a-4809-9b0b-5c71321539df" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b5818fea-28ce-4fc8-bf55-1bf215278bd0" />


---

# How to create Retention rules

```
A retention rule in an OCI bucket is like putting a “do not delete or modify” sticker on your files for a specified period of time.
During this period, no one can delete or modify the files — not even administrators.
You can choose between:
- Time‑bound rules (for example, retain files for 90 days)
- Indefinite rules (retain files permanently until the rule is removed)
If you lock the retention rule, it becomes permanent — even Oracle Support cannot undo it. Because of this, retention rules are very powerful and must be used with great care.
```

* **step 1:** Open the OCI menu and go to Storage -> Object Storage & Archive Storage -> Buckets and select your bucket.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/45bf3f9c-a439-426e-b16d-ab15f2b660da" />

* **step 2:** click Retention Rules under Resources and then click Create Rule.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c165c3f8-d556-49ae-8021-afacde2b21e9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/175e874f-8595-4c76-aaf0-19892bf92df7" />

* **step 3:** Choose the Rule Type and specify the Retention Period in days.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/53c9ea18-0300-4d04-bbac-1d0183b7b1bd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f8883e4f-4b6d-4a2e-bae2-60db7ae516d9" />

