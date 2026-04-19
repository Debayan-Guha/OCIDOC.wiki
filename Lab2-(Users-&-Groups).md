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

* **Step 1:** Click the Navigation Menu (hamburger icon) > Identity & Security > Domains.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/2aefeaf1-61cb-4f9c-928c-921487e1ee50" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/1d3804f4-3900-4618-bb0f-deadd102f26e" />

* **Step 2:** Select Your Domain: Choose the identity domain where you want to add the user (e.g., the Default domain). Switch to root compartment, we'll get the option Default Domain
```
1. Domain (The Security Container)
An Identity Domain is like a virtual "office building" where your users live.
- Purpose: It manages Identity and Authentication.
- Controls: Defines how people log in (Passwords, MFA, Single Sign-On).
- Default: Most users are created in the Default Domain.

2. Group (The Role)
A Group is a collection of users within a domain who share the same job function.
- Purpose: It manages Organization and Assignment.
- Logic: You don't give permissions to a person; you give them to a Group.
- Examples: `Admin-Group`, `Developer-Group`, `Finance-Group`.
```
🔑 Quick Comparison: How vs. What

| Level | Component | Key Function | Logical Question |
| :--- | :--- | :--- | :--- |
| **Level 1** | **Domain** | **Authentication** | "How do you prove who you are?" |
| **Level 2** | **Group** | **Association** | "Which team do you belong to?" |
| **Level 3** | **Policy** | **Authorization** | "What actions are you allowed to take?" |

```
🚀 The Implementation Workflow
To get a new person working in OCI, follow these steps in order:

1.  Enter the Domain: Choose where the user will live (usually "Default").
2.  Create the User: Add the individual's name and email.
3.  Create the Group: Create a team if it doesn't already exist.
4.  Add User to Group: Place the user inside the specific team.
5.  Apply Policy: Write the rule that tells the Group which resources
```

<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/48f25a74-bf07-4274-ad6d-afbc47c209b2" />

* **Step 3:** Click on Default Domain under that go to User management, there we'll get the option to create user
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/52b7246b-ac3e-47f9-88b7-b22f72133ada" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/1e15cb04-ffa6-4ee0-bf45-60797f609e22" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/6ff10c12-7e5d-45f0-88c1-da7122d99bed" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/28943320-c991-4571-8371-f5e1f48f97e7" />

* **Step 4:** Scroll down under User management we'll get an option to create group
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/1ae2f4b8-da4e-4f7b-b15c-1326b72ea33d" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/f8ce064a-6b4d-4884-88bd-4fc14299264f" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/dc889e08-1f9f-47ae-9fd4-11a4d4cfd643" />

* **Step 5:** select the specific group, and click Assign users to groups
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/cc9742f1-02d5-41f8-bd0a-3de2ef19cc32" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/a1982831-c65b-4ddc-89c0-009e1ad19562" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/51cc5bb0-e77d-473e-9967-ac628da061ad" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/73a20dbf-5774-4a7f-bbe8-6e8683b8eafc" />
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/f8336582-807b-44eb-aecd-6ae124ff936e" />


