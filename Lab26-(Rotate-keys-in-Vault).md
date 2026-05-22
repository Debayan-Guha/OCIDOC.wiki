# Key Rotation and Historic Key Versions in OCI

1. Crucial Security Note

   You must **never delete old key versions** after key rotation.

   Reason:

   OCI needs historical key versions to decrypt data that was encrypted before the rotation.

   If old key versions are deleted:

   - Previously encrypted data becomes unreadable
   - Block volumes may stop working
   - Boot volumes may fail to boot
   - Data corruption or permanent data loss can occur

---

2. How Key Rotation Works Behind the Scenes

   When a key is rotated, OCI creates a **new key version**.

   However:

   OCI does **not automatically re-encrypt old data immediately**.

   Instead, different portions of data remain encrypted with different key versions.

---

3. Old Data

   a. What happens to previously stored data?

   Old data remains encrypted using the **older key version**.

   OCI does not rewrite the entire block or boot volume after rotation.

   Reason:

   Re-encrypting huge storage volumes instantly would cause:

   - Massive performance drops
   - High system overhead
   - Downtime risks

   Easy takeaway:

   **Old data keeps using old keys.**

---

4. New Data

   a. What happens after rotation?

   Any new data written after rotation uses the **new key version**.

   Example:

   ```text
   Day 1 → Key Version 1 active
   Data A written → Encrypted using Version 1

   Day 30 → Key rotated
   Key Version 2 active

   Data B written → Encrypted using Version 2
   ```

   Easy takeaway:

   **New data uses new keys.**

---

5. Decryption Process

   a. How OCI reads encrypted data

   When OCI reads data:

   It automatically checks:

   - Which key version encrypted that block
   - Then uses the matching historical key version

   Example:

   ```text
   Old block → Decrypt using Version 1

   New block → Decrypt using Version 2
   ```

   This process is:

   - Automatic
   - Seamless
   - Invisible to users

   Users do not need to manually choose keys.

---

# How to rotate key

* **step 1:** Open the navigation menu, select Identity & Security, and click Vault.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/430772ff-2d43-440d-abc9-3bd423bc9b4a" />

* **step 2:** Click the name of your vault.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1de758a9-6a4d-4df2-a46a-79f31ba67919" />

* **step 3:** Click Master Encryption Keys. Click the name of the key you want to rotate.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6be2f52d-044e-4f54-a7ff-cc3b3cb6b60e" />

* **step 4:** Click the Rotate Key button.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dac76a04-e453-4fa5-8392-2c6ce650cb6e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/32e626c3-6a42-4fb3-a0e9-2f1b791ce33b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e805e054-a821-4d84-9a04-6162acbacf8b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0d45f425-8c45-4caa-afc9-e47e7e3fd35d" />
