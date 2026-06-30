# Understanding Key Rotation and Key Versions in OCI


| Question | Explanation |
|----------|-------------|
| 1. **Why must you never delete old key versions?** | You must **never delete old key versions** after key rotation.<br><br>**Reason:**<br><br>OCI needs historical key versions to decrypt data that was encrypted before the rotation.<br><br>If old key versions are deleted:<br><br>- Previously encrypted data becomes unreadable<br>- Block volumes may stop working<br>- Boot volumes may fail to boot<br>- Data corruption or permanent data loss can occur |
| 2. **What happens when a key is rotated?** | When a key is rotated, OCI creates a **new key version**.<br><br>However:<br><br>OCI does **not automatically re-encrypt old data immediately**.<br><br>Instead, different portions of data remain encrypted with different key versions. |
| 3. **What happens to previously stored data?** | Old data remains encrypted using the **older key version**.<br><br>OCI does not rewrite the entire block or boot volume after rotation.<br><br>**Reason:**<br><br>Re-encrypting huge storage volumes instantly would cause:<br><br>- Massive performance drops<br>- High system overhead<br>- Downtime risks<br><br>**Easy takeaway:**<br><br>**Old data keeps using old keys.** |
| 4. **What happens to new data after rotation?** | Any new data written after rotation uses the **new key version**.<br><br>**Example:**<br><br>```text<br>Day 1 → Key Version 1 active<br>Data A written → Encrypted using Version 1<br><br>Day 30 → Key rotated<br>Key Version 2 active<br><br>Data B written → Encrypted using Version 2<br>```<br><br>**Easy takeaway:**<br><br>**New data uses new keys.** |
| 5. **How does OCI decrypt encrypted data?** | When OCI reads data:<br><br>It automatically checks:<br><br>- Which key version encrypted that block<br>- Then uses the matching historical key version<br><br>**Example:**<br><br>```text<br>Old block → Decrypt using Version 1<br><br>New block → Decrypt using Version 2<br>```<br><br>This process is:<br><br>- Automatic<br>- Seamless<br>- Invisible to users<br><br>Users do not need to manually choose keys. |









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
