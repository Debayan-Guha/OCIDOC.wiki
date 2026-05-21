* **step 1:** Write the Core Policy Statements.
  - Allow Block Storage to use your keys:
 ```
Allow service blockstorage to use keys in compartment hub_compute_and_storage_compartment
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e8e1915a-26fc-4994-a352-2ad6a7e44635" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6c85ef21-072b-415e-976a-89397be2cf9f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9af76e40-1299-447e-b043-23c25250f9e6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/91d07b1e-fbd0-4f3a-8a7d-7736c22c5f32" />




* **step 2:** Go to Compute -> Instances and select your instance name.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/00b104cd-0076-48cb-81a9-af964bfcc02a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ac11ec3f-59ad-445a-8042-1c45f8a62be7" />



* **step 3:** Click Stop to safely power down the virtual machine. Wait until the instance status changes to Stopped.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/becaa65c-5752-4c05-93c8-09366f33c67b" />


* **step 4:** On the same instance details page, click Storage. Click the name of the boot volume to navigate directly to its individual details page.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4295b33d-fda2-44d9-b717-614bd3c19df8" />

* **step 5:** Find the Encryption Key field. Next to it, click Assign (or Edit if it already has a key).Select Encrypt using customer-managed keys.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/25aa9025-b87d-4d13-85c8-49e148b454b5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c04666bf-6bea-4734-a2b6-42ac9728e707" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c72008d0-d04b-48bf-bee2-f90bcc5d8d56" />


* **step 6:** Click Start at the top of the page to power the machine back on.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ee5aff14-07d5-4354-a1a5-528412dd6906" />









