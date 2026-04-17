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
<img width="1909" height="826" alt="image" src="https://github.com/user-attachments/assets/1127d19a-d7af-4146-be7d-84303e351bee" />

* Step 2- Navigate to Identity & Security and select the option Domain. 
<img width="1899" height="830" alt="image" src="https://github.com/user-attachments/assets/da493fe0-5a24-4ba9-88ca-2aec694c901c" />


* Step 3- Switch to root compartment, once we switch to root compartment we'll get the option Default Domain 
<img width="1895" height="577" alt="image" src="https://github.com/user-attachments/assets/ea05318a-eb94-428b-bd4a-15c9be687f95" />


* Step 4- Click on Default Domain under that go to User management, there we'll get the option to create user 
<img width="1891" height="806" alt="image" src="https://github.com/user-attachments/assets/1ac2f21f-01c8-45c5-ab49-caae4f9f7d41" />


* Step 5- To create user provide the following details:
  * Name: A unique identifier for the user (cannot be changed later).
  * Description: Optional, can be updated later.
  * Email: Optional, used for notifications and password resets. After that click on create
<img width="1895" height="879" alt="image" src="https://github.com/user-attachments/assets/3e319643-95dc-4fc7-8004-278ae03aaa5e" /> 
<img width="1906" height="877" alt="image" src="https://github.com/user-attachments/assets/badfaab0-f155-4bfd-9429-2d43caaeb9e7" />


* Step 6- Scroll down under User management we'll get an option to create group 
<img width="1909" height="883" alt="image" src="https://github.com/user-attachments/assets/4e2a3f82-b221-4ed4-b752-57d559275eea" />


* Step 7- To create group fill in the required details:
  * Name: A unique identifier (cannot be changed later).
  * Description: A short explanation of the group’s purpose (e.g., Group of developers managing compute and storage resources).
  * Below that we can also select the list of users we want to add in a newly created group.
<img width="1915" height="886" alt="image" src="https://github.com/user-attachments/assets/06c97700-12ee-42a7-a3a2-dc1e297eda72" /> 
<img width="1550" height="540" alt="image" src="https://github.com/user-attachments/assets/176207bb-dc00-419a-ac1f-df439a7b9997" />

* Step 8- If we have a existing group, then we have to go to the User management and inside that go to user and click on option group, there we can get a option Assign user to group 
<img width="1898" height="885" alt="image" src="https://github.com/user-attachments/assets/1ccca380-13f2-4b69-b72d-f6a280fd8e46" />
 <img width="1899" height="772" alt="image" src="https://github.com/user-attachments/assets/737c7a23-e864-4bfe-a5e1-b025e80a4335" /> 
<img width="1895" height="884" alt="image" src="https://github.com/user-attachments/assets/91ffd786-3df0-4992-af93-259523ff2f24" />

