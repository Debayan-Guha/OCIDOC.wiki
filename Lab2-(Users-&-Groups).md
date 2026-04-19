# Users
An OCI user is an individual or system account that requires access to cloud resources. Users do not have any permissions by default.` In OCI, you cannot assign a policy directly to a single user; you must assign the policy to a group and then add the user to that group.`

***User Creation workflow***
```
The standard workflow in OCI:
step 1.Create the user (global).
step 2.Create the group (global).
step 3.Add the user to the group.
step 4.Create a policy (at the tenancy or compartment level) that gives the group specific permissions on St practice1 compartment.
```


# Groups
A Group is a collection of users who share the same access requirements.` In OCI, you cannot assign a policy directly to a single user; you must assign the policy to a group and then add the user to that group.`
* **Standard Groups:** Static collections where users are added manually.
* **Dynamic Groups:** These do not contain users. Instead, they contain resources (like Compute instances or Functions) based on defined "matching rules". This allows resources to make authorized API calls to other services without needing hardcoded credentials.

# Comparison : Users vs. Groups
| Feature | User | Group |
| :--- | :--- | :--- |
| **Definition** | An individual identity (human or machine) | A logical collection of users |
| **Permissions** | None by default | Defined by Policies |
| **Scope** | Global across all regions in a tenancy | Global across all regions in a tenancy |
| **Assignment** | Belongs to one or more groups | Contains one or more users |

# How to create users and groups
* Step 1- Select burger menu 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cf0128c0-09b3-40f6-9363-0baec57cbff9" />

* Step 2- Navigate to Identity & Security and select the option Domain. 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/70415dc1-44c7-4d7b-827e-1af9e82e9695" />

* Step 3- Switch to root compartment, once we switch to root compartment we'll get the option Default Domain 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1b4739ed-6f78-4fdc-826c-7ecd30838521" />


* Step 4- Click on Default Domain under that go to User management, there we'll get the option to create user 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/07c980ab-6cb7-43f2-afa4-11fbe4ba4f81" />


* Step 5- To create user provide the following details:
  * Name: A unique identifier for the user (cannot be changed later).
  * Description: Optional, can be updated later.
  * Email: Optional, used for notifications and password resets. After that click on create
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8449409c-41a5-40c6-8cb6-26cd0ce16c3c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f78d19de-1c68-4e7d-97a6-26f533668a37" />


* Step 6- Scroll down under User management we'll get an option to create group 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/172ab852-8758-425d-9607-ce93b2963666" />

* Step 7- To create group fill in the required details:
  * Name: A unique identifier (cannot be changed later).
  * Description: A short explanation of the group’s purpose (e.g., Group of developers managing compute and storage resources).
  * Below that we can also select the list of users we want to add in a newly created group.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e9ef7b99-5bd8-473a-9e69-93bf4a4bf82f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2b7f2ebc-58cf-4a22-a7fa-77001ad4e743" />

* Step 8- If we have a existing group, then we have to go to the User management and inside that go to user and click on option group, there we can get a option Assign user to group 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4e19f8c6-ac69-41a2-a528-03f631f3f7ea" />
 <img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8c1fbe84-94c7-4af3-a5bf-6e6dca788fa8" /> 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5170a9ce-77b3-4f61-8a67-65bd1d3462b2" />

