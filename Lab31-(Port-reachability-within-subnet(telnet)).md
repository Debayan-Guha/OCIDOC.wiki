# Objective of this Lab

Design and configure a complete OCI networking environment from scratch and verify both internet connectivity and private communication between two virtual machines.

**Task**
1. Create a Virtual Cloud Network (VCN) from scratch.
2. Configure all required networking components:
   * Public and Private Subnets
   * Route Tables
   * Internet Gateway
   * Security Lists
   * Network Security Rules
3. Launch a Production (Prod) VM Instance in the appropriate subnet.
4. Install the Telnet utility on the Prod instance.
5. Verify external network connectivity by:
   * Checking internet access.
   * Testing connectivity to Google's public IP using Telnet.
6. Launch a Development (Dev) VM Instance.
7. Configure the Dev instance networking from scratch, including:
   * Subnet configuration
   * Route tables
   * Security lists
   * Required ingress and egress rules
8. Ensure both instances can communicate through OCI private networking.
9. Using the Prod instance, perform a Telnet connectivity test to the Dev instance using its private IP address.
10. Validate that all required network security configurations permit the communication.






# Steps

* **step 1 :** We will create new security list of the public subnet for the production server.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/26c69172-319c-4d8b-a0e3-c256ed0af6a8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3ae9bf09-b407-4f2f-8d54-05d9bc5ee4b6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/72d15eb7-c12b-4ab6-92fc-74a8fedd3fa3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b93272ce-8c36-4cd6-b6f3-6434e139bfcc" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/65ec7b45-fb22-4fbb-b24d-cf1f68d90f79" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9bd2d570-1cf8-467c-a313-bf6f95ad549c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b90e2bc7-929f-4d0e-8e52-80c46f98bf04" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/26ac3b09-078d-4645-954d-1f3cc2849b40" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/34c0c38c-826a-4f45-a373-d3723194508c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/344e0202-a66b-4d2c-8833-af99958844b6" />

When multiple security lists are attached to a single subnet, OCI combines all their rules together. This can cause unexpected security gaps because a broader rule in an old list will override a strict rule in a new list.To ensure the subnet enforces only your new configurations, it is best practice to remove the old list and keep only the custom one active.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9c8feeb2-6d32-40ab-850d-8978f6edc5b0" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d70cf492-f11b-4e99-b770-96858e91cd6c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e1bc36b3-9bc5-42b5-82da-2c4225f915d5" />


* **step 2 :** Install the Telnet utility and verify external network connectivity by checking broad internet access and testing connectivity to Google's public IP infrastructure.

```
sudo -i
```
```
yum install telnet
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/82729683-0983-4cbe-8284-7e4f093ce099" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c459cf2f-7650-4b46-a029-f373650cc09d" />



* **step 3 :** We will create new security list of the private subnet for the development server.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3f7bce99-6d82-4765-92ae-a01f247df91e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f2634df8-c2b5-46b1-805c-b17fb49dc2b9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/95d1b555-79ba-402a-82f8-140acda9369d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f92c53c4-d96e-49f1-9032-0a009716bc2a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/278bb78e-a655-446e-ac5b-f23b98d05188" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6b9b32f3-6900-41fc-b8c8-553040be36b7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/55465c48-009f-4145-aee3-1ff9b3b44f6a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/eb48d00d-f126-4502-9cfe-799097a08007" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c6f3b6b1-a920-4b72-9cae-335f34e2bc87" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/07bb1592-d410-4e9e-9c27-80f8afc16201" />



























