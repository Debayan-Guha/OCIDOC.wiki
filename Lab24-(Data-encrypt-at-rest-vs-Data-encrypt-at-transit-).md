# Data at Rest (Stored Data)

* **What it includes :** Data at Rest refers to any data stored on disk in OCI.
  * **Examples:**
     - Files
     - Databases
     - Backups
     - Virtual hard drives
     - Snapshots

* **How OCI protects Data at Rest**

  * ***Encryption is automatic :*** 

    * OCI automatically encrypts stored data.  
    * No manual setup is required.

  * ***Uses AES-256 encryption :***

    * OCI uses **AES-256**, a very strong encryption standard.
    * It is the same level of security used by:
      - Banks
      - Financial institutions
      - Government systems

  * ***Encryption key options :***

    * You can choose:

      - **OCI-managed keys** → Oracle manages encryption keys automatically.
      - **Customer-managed keys using OCI Vault** → You control your own encryption keys.

* **Examples of Data at Rest :**

  * Database stored in OCI Base Database Service 
  * File stored in Object Storage  
   (Example: photo, document, backup)
  * Block volume attached to a virtual machine

* **Easy takeaway**

  * Your stored data is protected with a strong digital lock.
  * Even if someone steals the hard drive, they cannot read the data without the encryption key.

---

# Data in Transit (Moving Data)

* **What it includes :** Data in Transit refers to any data moving across a network in OCI.

  * **Examples:**
     - Data moving from your laptop to OCI
     - Communication between OCI services
     - Data transfer between OCI regions/data centers
     - File uploads and downloads

* **How OCI protects Data in Transit**

  * ***Uses TLS 1.2+ encryption :***

    * OCI secures moving data using **TLS 1.2+**.
    * This is the same security standard used by:
      - Online banking
      - Shopping websites
      - HTTPS websites

  * ***Encrypted communication :***

    * OCI automatically encrypts:
      - API calls
      - Console access
      - File uploads
      - File downloads
      - Service-to-service communication

  * ***Private and hybrid connectivity protection :***

    * OCI supports secure connection methods:

      - **IPSec VPN** → Creates an encrypted tunnel over the public internet.
      - **FastConnect** → Dedicated private connection that bypasses the public internet.

* **Examples of Data in Transit :**

  * Uploading a file from your computer to Object Storage  
  * Downloading a backup from OCI  
  * Communication between OCI services across regions  
  * A compute instance sending data to a database

* **Easy takeaway**

  * Your moving data is protected inside a secure encrypted tunnel.
  * Even if attackers intercept the network traffic, they cannot read the data without proper decryption.

