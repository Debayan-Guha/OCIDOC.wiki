* **step 1:**

**instances**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/242b8b47-2a63-4a73-9c5a-6ee6a2f0307f" />

**subnets**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/35f2da61-3ae6-4549-a001-daa77c7dc28d" />

**public subnet security list**
<img width="1225" height="533" alt="image" src="https://github.com/user-attachments/assets/4f682e17-6c5d-455d-b77f-850d6fcf46da" />

**private subnet security list**
<img width="1225" height="516" alt="image" src="https://github.com/user-attachments/assets/6563960d-d630-4a8e-a051-923b5ad63fd7" />


* **step 2:** Checking ping and port from public to private instance.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a99b8092-94c7-408c-8426-59d15da7b215" />
<img width="821" height="364" alt="image" src="https://github.com/user-attachments/assets/4fe312c8-ed57-45f0-ad63-4c9548934314" />



* **step 3:** Copy the Private Instance Key to the public instance
<img width="849" height="460" alt="image" src="https://github.com/user-attachments/assets/996c6c38-6ee3-467e-b3fb-b4a84c87e88d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d2f5320c-6ddc-49f4-b36b-ed79ddc2bcf1" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fac70c44-fd92-4877-81c6-bb96a46c4b5e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/67972ee3-8e76-472c-9d72-5984e5335d2e" />



* **step 4:** Change the permission of the newly create private key in the public instance
```
ls -l private_instance_pk.key
```
```
chmod 600 private_instance_pk.key
```
<img width="849" height="460" alt="image" src="https://github.com/user-attachments/assets/6d83a9dd-a8a8-4ed4-b433-7a6642960b3d" />




* **step 5:** Connect to the private instance

```bash
ssh -i /home/opc/private_instance_pk.key opc@10.0.2.56
```
<img width="849" height="460" alt="image" src="https://github.com/user-attachments/assets/cc628b58-f1d7-4caa-822c-3730284ca309" />








