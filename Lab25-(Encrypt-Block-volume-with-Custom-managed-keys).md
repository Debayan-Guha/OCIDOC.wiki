* **step 1:** Write the Core Policy Statements.
  - Allow Block Storage to use your keys:
 ```
Allow Block Storage to use your keys:textAllow service blockstorage to use keys in compartment <your_key_compartment>
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e8e1915a-26fc-4994-a352-2ad6a7e44635" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6c85ef21-072b-415e-976a-89397be2cf9f" />



* **step 2:** Go to Storage -> Block Volumes.
* **step 3:** Click the name of the block volume you want to update.
* **step 4:**Click More Actions at the top, then select Assign Encryption Key.
* **step 5:**Select Encrypt using customer-managed keys.
* **step 6:**Select your target Vault and Master encryption key.
* **step 7:**Click Assign Key.