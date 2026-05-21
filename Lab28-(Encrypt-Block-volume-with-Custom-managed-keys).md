* **step 1:** Write the Core Policy Statements.
  - Allow Block Storage to use your keys:
 ```
Allow service blockstorage to use keys in compartment hub_compute_and_storage_compartment
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e8e1915a-26fc-4994-a352-2ad6a7e44635" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6c85ef21-072b-415e-976a-89397be2cf9f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9af76e40-1299-447e-b043-23c25250f9e6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/91d07b1e-fbd0-4f3a-8a7d-7736c22c5f32" />


* **step 2:** Go to Storage -> Block Volumes.Click the name of the block volume you want to update.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5083c9a7-48fd-4cb8-bc0b-c463815563c2" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ef1b6a9d-51cc-4874-a4c5-c7e771ca775e" />

* **step 3:** Click More Actions at the top, then select Assign Encryption Key.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b35de567-d6c0-42c9-beaf-469c19066ab1" />

* **step 4:** Select Encrypt using customer-managed keys.Select your target Vault and Master encryption key.Click Assign Key.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/86838479-4558-4242-a99a-7f19515016b9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6375e3fd-3fab-474a-9acd-dfe8096436c6" />





