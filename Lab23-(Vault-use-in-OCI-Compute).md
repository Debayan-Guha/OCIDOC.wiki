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
### Protection Mode

Protection Mode determines **how and where OCI Vault stores and protects an encryption key**. 

| Option | Details |
|--------|---------|
| **HSM-Protected Keys (Maximum Security)** | Think of this like keeping your locker key inside a bank vault.<br><br>• The encryption key is created inside special secure hardware called an HSM (Hardware Security Module).<br>• The key never comes outside that hardware.<br>• Nobody can export or copy it.<br>• Very high security (FIPS 140-2 Level 3 certified).<br><br>**Example:** Suppose a bank stores customer data.<br><br>The bank uses an HSM-protected key because:<br>• Even admins cannot download the key.<br>• Hackers cannot steal it easily.<br>• The key always stays inside secure hardware.<br><br>**Downside:** More expensive 💰 |
| **Software-Protected Keys (Cheaper Option)** | Think of this like keeping your locker key in a locked digital safe instead of a physical bank vault.<br><br>• The key is still encrypted for safety.<br>• But it is stored on a secure server, not directly inside HSM hardware.<br>• HSM still protects the master key, but the actual key storage is software-based.<br><br>**Example:** A normal company website storing app secrets may use software-protected keys because:<br>• It is secure enough for most use cases.<br>• Costs less than HSM.<br>• Easier and cheaper to manage.<br><br>**Downside:** Slightly less secure than HSM-protected keys. |


  * ***Key Shapes (Algorithms)***

Key shapes define the **type of encryption algorithm** used by OCI Vault keys.


| Key Type | Details |
|----------|---------|
| **Symmetric Keys (AES - Advanced Encryption Standard)** | The same key encrypts the data.<br>The same key decrypts the data.<br><br>**Where it is used**<br>• Databases<br>• Block Volumes<br>• Object Storage<br>• Backups<br><br>**Why use Symmetric Keys?**<br>• Faster encryption ⚡<br>• Efficient for large amounts of data<br>• Best for stored data (**Data at Rest**) |
| **Asymmetric Keys** | Asymmetric encryption uses two different keys.<br><br>• Public Key → Used to encrypt data<br>• Private Key → Used to decrypt data<br><br>OCI supports mainly two asymmetric algorithms:<br><br>**RSA (Rivest–Shamir–Adleman)**<br>**Where it is used**<br>• TLS/SSL certificates<br>• Secure communication<br>• Encryption & decryption<br>• Digital signatures<br><br>**ECDSA (Elliptic Curve Digital Signature Algorithm)**<br>**Where it is used**<br>• Digital signatures<br>• Authentication<br>• TLS/SSL security<br>• Verification systems<br><br>**Why use ECDSA?**<br>• Faster than RSA<br>• Uses smaller key sizes<br>• More efficient security<br>• Commonly used in modern secure websites and mobile applications |


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a3e21dfd-4b61-4c29-9488-d41a576465ae" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/605a4db0-b49b-4e91-9384-cabf1c85de48" />
















