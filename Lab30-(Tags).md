# Tags
Tags are your main tool for grouping and organizing resources in OCI, making them easier to find, manage, and report on.

## Example 
Here’s the simple breakdown:

- Grouping: You can put a tag on 10 different resources (like 5 virtual machines, 3 databases, and 2 storage buckets) that all say "Project: Alpha". Now, even though they are different types of things, you've grouped them together as part of the same project.

- Organizing: Instead of remembering complex IDs, you can search for everything tagged "Environment: Test" to see only your test resources, or "CostCenter: Finance" to track spending.

## Tag Namespace Scope & Visibility
* If an administrator creates a tag namespace and tag keys at the root compartment (tenancy) level, those tags are visible and available for use in all child compartments and sub-compartments below it.
* If you create a tag namespace inside a specific child compartment (not the root), that tag is only available within that compartment and its sub-compartments.
* It cannot be used in the root or in other sibling compartments.

## Tag Value Behavior
* While the tag definition is inherited downward (root → child), the actual tagging of resources does not automatically apply tags to child resources.
* You still have to manually tag each resource, or use automation to inherit tag values.



## Importance of Tags

### 1. Organization & Grouping (Most Common)

| Use Case | Example |
| :--- | :--- |
| Group resources by project | Project.Name = "Alpha" |
| Group by environment | Environment = "Production" / "Test" / "Dev" |
| Group by department | Department = "Finance" / "HR" / "IT" |
| Group by application | Application = "CRM" / "ERP" |
| Group by owner | Owner = "JohnSmith" |

**Benefit:** Quickly find all resources related to a specific project, regardless of which compartment they live in.

### 2. Cost Tracking & Chargeback

| Use Case | Example |
| :--- | :--- |
| Track spending by project | Project.Name = "Alpha" (then filter cost reports by this tag) |
| Track by cost center | CostCenter = "CC-12345" |
| Track by business unit | BusinessUnit = "Retail" |
| Allocate cloud costs internally | Show Finance exactly how much each department spent |

**Benefit:** OCI Cost Analysis lets you group and filter by tags — perfect for showback or chargeback to departments.

### 3. Access Control (Tag-Based IAM Policies)

| Use Case | Example Policy |
| :--- | :--- |
| Dev team can only manage resources with their project tag | allow group DevAlpha to manage instances where target.resource.tag.Project.Name = 'Alpha' |
| Prevent production changes unless resource has "Safe" tag | allow group Operators to update instances where target.resource.tag.ChangeWindow = 'Approved' |
| Grant audit team read-only access to all "Compliance" tagged resources | allow group Auditors to read all-resources where target.resource.tag.Compliance = 'Required' |

**Benefit:** Write one policy instead of dozens — tags handle the rest.

### 4. Automation & Lifecycle Management

| Use Case | Example |
| :--- | :--- |
| Auto-delete test resources at night | Run a script to delete everything with Environment = "Test" and AutoDelete = "True" |
| Auto-start/stop instances on schedule | Script checks tag Schedule = "BusinessHours" |
| Take backups only for production resources | Backup script looks for Backup = "Daily" or Environment = "Production" |
| Auto-tag orphaned resources | Scan for untagged resources and add Orphaned = "True" |

**Benefit:** Automation becomes simple — just read tags and act.

### 5. Resource Lifecycle (Retirement & Cleanup)

| Use Case | Example |
| :--- | :--- |
| Mark resources for deletion | DeletionDate = "2025-12-31" |
| Flag deprecated resources | Status = "Deprecated" |
| Identify stale resources (by creation tag) | Created = "2022-01-01" (find and review old resources) |

**Benefit:** Prevent forgotten resources from running up costs.

### 6. Search & Discovery

| Use Case | Example |
| :--- | :--- |
| Find all resources for a specific customer | CustomerID = "CUST-5678" |
| Find resources by launch date | LaunchDate = "2025-01-15" |
| Find all resources with missing tags | Use OCI Search to find tag.Project.Name = null |

**Benefit:** OCI Search lets you query tags instantly across the entire tenancy.

### 7. Compliance & Governance

| Use Case | Example |
| :--- | :--- |
| Mark resources subject to compliance rules | ComplianceStandard = "PCI-DSS" / "HIPAA" / "GDPR" |
| Indicate encryption requirements | Encryption = "Required" |
| Show data classification | DataClassification = "Confidential" / "Public" |

**Benefit:** Auditors can quickly see which resources fall under which compliance framework.

### 8. Operational Runbooks & Support

| Use Case | Example |
| :--- | :--- |
| Define maintenance window | MaintenanceWindow = "Sunday-2AM" |
| Define support escalation level | SupportTier = "Gold" / "Silver" |
| Define on-call team for this resource | OnCallTeam = "Infra-OnCall" |
| Link to runbook documentation | RunbookURL = "https://company.com" |

**Benefit:** Operations teams know exactly how to handle a resource by reading its tags.


##  Types of Tags
### Free-Form Tags in OCI
Free-form tags provide a simple and flexible way to assign metadata on the spot without any advanced pre-planning. They consist strictly of a basic key-value pair, such as "project": "alpha", and can be applied by any user who has standard permissions to tag resources. However, because they lack centralized structure, free-form tags cannot be used to write IAM access control policies or enforce governance rules.

Imagine you have a blank sticky note and a pen. You can write anything you want on it and stick it on any resource. There is no pre-approved list of what you can write.

#### Example:
* On a compute instance, you write: "purpose": "testing"
* On a storage bucket, you write: "owner": "John"

#### Key characteristics:
* Very flexible — no need to ask an administrator first
* No predefined structure
* Cannot be used for access control (IAM policies)
* Best for temporary or informal organization


### Defined Tags in OCI
Defined tags offer a structured approach to cloud governance, requiring administrators or users with specialized tag-namespace management permissions to pre-plan and configure them. They use a three-part schema consisting of a Namespace, a Key, and a Value, as seen in the example "Finance.CostCenter": "CC-123". This structure gives defined tags powerful capabilities, allowing administrators to use them directly in IAM policies and enforce strict governance rules, such as requiring specific tags at resource creation or restricting the allowed values.

Imagine you work in a large office. Before using any label, an administrator creates an official label sheet (called a namespace) with predefined fields (called keys). You can only use the labels that already exist on that sheet. You cannot create your own.

#### Example:
Administrator first creates:

* Namespace: Finance
* Keys inside namespace: CostCenter, ProjectCode

Then you, as a normal user, can only apply:

* Finance.CostCenter = "CC-123"
* Finance.ProjectCode = "ALPHA-01"

#### Key characteristics:

* Consistent across the entire organization
* Requires administrator setup first
* Can be used in IAM policies for access control
* Can enforce rules (e.g., only allow specific values, require certain tags on all resources)
* Best for permanent, formal, or compliance-related tagging




# How to create Tags

* **step 1:** Open the OCI Navigation Menu, go to Governance & Administration (or Identity & Security), and click Tag Namespaces.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/05ca77c6-46d3-4ccc-9d8d-e0827d8c2117" />

* **step 2:** Click the Create Namespace Definition button.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1e644b49-a0da-4f5c-9595-c02b1f4a389e" />

* **step 3:** Complete the form details. Click Create Tag Namespace at the bottom of the screen to finalize the setup.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c9345cf8-5c12-4632-a648-a43c2a4394b3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bdd62196-652f-490b-b5b9-9a2c990ba472" />

* **step 4:** Click the name of your newly created tag namespace from the Tag Namespaces list page.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/edd05421-6fda-4631-bf2f-4fed77a997cb" />

* **step 5:** Scroll down to the Tag Key Definitions section and click the Create Tag Key Definition button.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d6a920ce-af62-4366-9eac-25d979c9f70d" />

* **step 6:** Configure the tag key and values. Click the Create button to save your new key and its allowed values.
  * **Static Values** allow users to manually type any text into an open field when tagging a resource, offering maximum flexibility but risking typos and inconsistent naming.
  * **List of Values (LOV)** restricts user input to a predefined drop-down menu managed by an administrator, ensuring strict data consistency for cost tracking and automation.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7e248db5-1a0a-4814-a6ca-41b21e296907" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/14e0de05-2f84-4e8c-8c44-e81f3da7e4bb" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/33e12818-0f26-41f9-b92d-b041075d7077" />





# How to delete Tags
* **step 1:** Retire the Tag Definition 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a7b6d921-9e23-4dbe-8efd-bbd1d0b9cc9a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e8a3a830-5fde-4b52-b48d-ea178d5a53fd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4d56379d-56d2-4ee8-9ddd-28ce332ecbf8" />

* **step 2:** Delete the Tag Definition
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f8a3a1ec-5281-46de-b8cb-4be465404afe" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c4912d39-ff92-4f4a-9951-70fd17cf659f" />

* **step 3:** Retire the Tag namespace 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/321a1d74-71b5-4622-a896-b2bd418e2e0c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2a24cf3d-4749-4e2a-98f9-de1f3c00c76b" />


* **step 4:** Delete the Tag namespace
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8234f49a-a1a1-4ab5-889d-6907e65d482c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fc104cce-095a-4509-b35d-dbee346be8ca" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0bd6ffc8-cd30-40e5-9ce4-3202ec4c161d" />












