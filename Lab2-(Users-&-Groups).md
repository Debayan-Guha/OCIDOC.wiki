# Users
An OCI user is an individual or system account that requires access to cloud resources. Users do not have any permissions by default.` In OCI, you cannot assign a policy directly to a single user; you must assign the policy to a group and then add the user to that group.`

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
