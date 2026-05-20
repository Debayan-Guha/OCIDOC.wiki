# What is OCI Vault?

Think of **OCI Vault** as a highly secure, centralized **key and secret manager**.

Instead of storing **encryption keys** or **database passwords** in code or plain text files, you store them in a **vault** — a logical container that keeps them **safe, audited, and controlled**.

**OCI Vault** (formerly called **Key Management Service**) is a cloud-based service that lets you **centrally manage the encryption keys** protecting your data in OCI.

It also allows you to securely store **secrets**, such as:

- Passwords  
- API Keys  
- TLS/SSL Certificates  
- Database Credentials  

This helps improve **security**, **access control**, and **compliance** by avoiding hardcoded sensitive information in applications.



# How to create Vault and master key

* **step 1:** Open the navigation menu, select Identity & Security, and click Vault (found under Key Management & Secret Management).
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/08fa8c8d-9406-4f26-8719-bcdc27c7d095" />

* **step 2:** Click Create Vault.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/52a73ad1-2bc4-48e8-9bf9-4c4048a13caf" />

  - Vault Type: Decide whether you want a standard vault or a Virtual Private Vault.
     - ***Note: Checking the virtual private option assigns a dedicated, isolated hardware security module (HSM) partition, which introduces additional monthly infrastructure costs.***
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c43ebfa2-eb93-47ac-b432-ad957379c2fb" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2a49af1e-01b6-47e9-a092-c842b4d392af" />

* **step 3:** On the Vaults list page, click the name of the vault you just created.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/800e7ef9-8943-45e2-8da9-3b809724c9a3" />

* **step 4:** Under the Resources section on the left side of the page, select Master Encryption Keys and Click Create Key.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c1c49a8a-aa62-4493-972d-3b519178004f" />

  * ***Protection Mode:***

    - **HSM-Protected Keys (Maximum Security)**

       Think of this like keeping your locker key inside a bank vault.

      - The encryption key is created inside special secure hardware called an HSM (Hardware Security Module).
      - The key never comes outside that hardware.
      - Nobody can export or copy it.
      - Very high security (FIPS 140-2 Level 3 certified).
      - ***Example :*** Suppose a bank stores customer data.

       The bank uses an HSM-protected key because:

        - Even admins cannot download the key.
        - Hackers cannot steal it easily.
        - The key always stays inside secure hardware.

        - Downside: More expensive 💰

    - **Software-Protected Keys (Cheaper Option)**

       Think of this like **keeping your locker key in a locked digital safe instead of a physical bank vault**.

   - The key is still **encrypted for safety**.
   - But it is stored on a **secure server**, not directly inside **HSM hardware**.
   - HSM still protects the **master key**, but the actual key storage is **software-based**.

   - ***Example :*** A normal company website storing app secrets may use **software-protected keys** because:

      - It is **secure enough** for most use cases.
      - Costs **less than HSM**.
      - Easier and cheaper to manage.

   - ***Downside :*** Slightly less secure than **HSM-protected keys**.



  * ***Key Shapes (Algorithms)***

Key shapes define the **type of encryption algorithm** used by OCI Vault keys.

There are mainly **two types of keys**:

    * **Symmetric Keys (AES - Advanced Encryption Standard)**

      - The **same key encrypts the data**.
      - The **same key decrypts the data**.

      * **Where it is used**

Symmetric keys are mainly used for **Data at Rest** (stored data), such as:

        - Databases  
        - Block Volumes  
        - Object Storage  
        - Backups  

      * **Why use Symmetric Keys?**

        - Faster encryption ⚡
        - Efficient for large amounts of data
        - Best for stored data (**Data at Rest**)



    * **Asymmetric Keys**

Asymmetric encryption uses **two different keys**:

      - **Public Key** → Used to encrypt data  
      - **Private Key** → Used to decrypt data  

Unlike symmetric encryption, the keys are different.

OCI supports mainly **two asymmetric algorithms**:

      * ***RSA (Rivest–Shamir–Adleman)***

RSA is a widely used asymmetric encryption algorithm.

        * **Where it is used**

          - TLS/SSL certificates  
          -  Secure communication  
          - Encryption & decryption  
          - Digital signatures  

      * ***ECDSA (Elliptic Curve Digital Signature Algorithm)***

ECDSA is another asymmetric algorithm based on **Elliptic Curve Cryptography (ECC)**.

        * **Where it is used**

          - Digital signatures  
          - Authentication  
          - TLS/SSL security  
          - Verification systems  

        * **Why use ECDSA?**

          - Faster than **RSA**
          - Uses **smaller key sizes**
          - More efficient security
          - Commonly used in **modern secure websites and mobile applications**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a3e21dfd-4b61-4c29-9488-d41a576465ae" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/605a4db0-b49b-4e91-9384-cabf1c85de48" />
















