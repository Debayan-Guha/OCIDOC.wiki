# Create project Structure

```text
flipkart
|____global
| |____compartment
| | |____main.tf
| | |____outputs.tf
| | |____variables.tf
| | |____terraform.tfvars
| | |____.terraform.lock.hcl
| | |____provider.tf
| | |____.terraform
| | | |____modules
| | | | |____flipkart_cmp
| | | | |____flipkart_compute_and_storage_cmp
| | | | | |____compartment_module.tf
| | | | | |____outputs.tf
| | | | | |____variables.tf
| | | | |____flipkart_networking_cmp
| | | | | |____compartment_module.tf
| | | | | |____outputs.tf
| | | | | |____variables.tf
| | | | |____modules.json
| | | |____providers
| | | | |____registry.terraform.io
| | | | | |____hashicorp
| | | | | | |____oci
| | | | | | | |____8.11.0
| | | | | | | | |____linux_arm64
| | |____terraform.tfstate
| | |____terraform.tfstate.backup
|____modules
| |____compute
| | |____instance_module.tf
| | |____variables.tf
| | |____outputs.tf
| |____compartment
| | |____compartment_module.tf
| | |____variables.tf
| | |____outputs.tf
|____environment
| |____dev
| | |____compute
| | | |____main.tf
| | | |____data.tf
| | | |____outputs.tf
| | | |____.terraform
| | | | |____modules
| | | | | |____flipkart_vm1
| | | | | |____modules.json
| | | | |____providers
| | | | | |____registry.terraform.io
| | | | | | |____hashicorp
| | | | | | | |____oci
| | | | | | | | |____8.11.0
| | | | | | | | | |____linux_arm64
| | | |____.terraform.lock.hcl
| | | |____provider.tf
| | | |____terraform.tfstate
| | | |____terraform.tfstate.backup
| |____prod
| |____uat
|____secrets
| |____api_private_key.pem
| |____flipkart_vm_public_key.pem
```



---




# Create compartment

1. `/modules/compartment`

***compartment_module.tf***
```tf
resource "oci_identity_compartment" "generated_oci_identity_compartment" {
  compartment_id = var.parent_id
  name           = var.cmp_name
  description    = var.cmp_description
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d5e91161-9a9f-4971-9adc-e86e22635ab6" />


***variables.tf***
```tf
variable "parent_cmp_id" {
  type        = string
  description = "The OCID of the parent compartment or tenancy where this compartment will be created."
}

variable "cmp_name" {
  type        = string
  description = "The descriptive name assigned to the OCI compartment."
}

variable "cmp_description" {
  type        = string
  description = "A brief explanation of what resources this compartment will hold."
}

```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/52f90c07-5a7a-4c41-ad9c-1e1b4b45f5af" />


***outputs.tf***

```tf
output "cmp_id" {
  value = oci_identity_compartment.generated_oci_identity_compartment.id
  description = "The OCID of the newly created compartment."
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4770114e-bb8e-4314-a052-df619d0e3cac" />




2. `/global/compartment`

a. ***main.tf***

```tf
module "flipkart_cmp" {  
  source = "/home/debayanguh/flipkart/modules/compartment"

  parent_cmp_id = var.parent_cmp_id
  cmp_name = "flipkart_cmp"
  cmp_description = "Parent compartment for Flipkart infrastructure"
}

module "flipkart_compute_and_storage_cmp" {  
  source = "/home/debayanguh/flipkart/modules/compartment"

  parent_cmp_id = module.flipkart_cmp.cmp_id
  cmp_name = "flipkart_compute_and_storage_cmp"
  cmp_description = "Compartment for compute and storage resources"
}

module "flipkart_networking_cmp" {  
  source = "/home/debayanguh/flipkart/modules/compartment"

  parent_cmp_id = module.flipkart_cmp.cmp_id
  cmp_name = "flipkart_networking_cmp"
  cmp_description = "Compartment for networking resources"
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d5322680-a92e-427c-b52a-a3aba3022837" />



b. ***variables.tf***

```tf
variable "parent_cmp_id" {
  type        = string
  description = "The OCID of the parent compartment or tenancy where this compartment will be created."
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6d83728c-a905-42d4-b179-ccec89ef2467" />


c. ***terraform.tfvars***

- **`terraform.tfvars` = `.env` file for Terraform** — it stores variable values to avoid hardcoding, loads automatically, but you **CAN** use other filenames like `dev.tfvars` with the `-var-file` flag (`terraform apply -var-file="dev.tfvars"`), and files ending with `.auto.tfvars` also load automatically.

```tf
parent_cmp_id = "ocid1.compartment.oc1..aaaaaaaafmr7kjhvuqp3iiooxuwft7lsvqfmuq4nxfdex6jf326vce4ur4ua"
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/52de3e90-d6a2-40b2-a125-d8816797a349" />



d. ***outputs.tf***

```tf
output "flipkart" {
  value = {
    flipkart_cmp_id   = module.flipkart_cmp.cmp_id
    flipkart_compute_and_storage_cmp_id  = module.flipkart_compute_and_storage_cmp.cmp_id
    flipkart_networking_cmp_id  = module.flipkart_networking_cmp.cmp_id
  }
  description = "Map of all compartment OCIDs"
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dd0526c6-2597-4c0e-81b6-c12e371f7156" />


e. ***provider.tf***

```tf
provider "oci" {
  
  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
  user_ocid        = "ocid1.user.oc1..aaaaaaaacb7wiea2dkt6ao5lxpqyniwlxvuckblhfy5eela7lzhdmqlukkha"
  fingerprint      = "5c:96:57:6b:50:15:ef:bd:d1:e1:06:84:47:d9:d3:ec"
  private_key_path = "/home/debayanguh/flipkart/secrets/api_private_key.pem"
  region           = "eu-frankfurt-1"
  
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a7b936b7-06b1-41b2-936c-f5e35fa13e13" />



***creating api key***
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/759363b8-3fb9-4006-bc7e-1cef9ced2ec4" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/18c605dc-a099-44f9-99e8-0c3b5fba6648" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8d23d156-7bd5-4350-8fea-3276defc6e59" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/93508f36-c700-42d8-b241-a9d1005bc960" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d9d49dde-3c5d-4c20-9767-aeb66cc0725e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c62bb983-cab4-4967-aac8-b50c3ec9fcb8" />



f. ***`init` `plan` `apply`***

```bash
terraform init
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/33676bf0-0cd1-4baa-8048-ca5bb3df9bdb" />

```bash
terraform plan
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2fe0fb24-20b3-4a2d-9acc-28a658d5f771" />

```bash
terraform apply
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/16e814ec-02a4-4085-b14e-1c30c43924d0" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/29f73fc1-225c-4e7d-b9ee-3baa312c2c45" />


g. ***`destroy`***

```bash
terraform destroy
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4dbb4983-2e68-419a-97b7-a0c2a031b2f8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0ebd2d25-f919-4e74-afe1-6a0f05db037b" />



- **Why Terraform Destroy Doesn't Delete Compartments**

`terraform destroy` **does not delete OCI compartments by default** because of a built-in safety feature. VMs get deleted because they're considered ephemeral resources.

When you enable `enable_delete = true` and run `terraform destroy`, **EVERYTHING** inside that compartment gets deleted too. This action is PERMANENT and IRREVERSIBLE. Use it ONLY in non-production environments. ALWAYS review what will be destroyed first `terraform plan -destroy` .

- **🤔 Why VMs Are Deleted**

Resources like `oci_core_instance` (VMs) are treated differently:

| Aspect | Compartments | VMs (Compute Instances) |
|--------|-------------|------------------------|
| **Nature** | Organizational containers | Ephemeral compute resources |
| **Default behavior** | 🔒 Protected (not deleted) | 🗑️ Deleted on destroy |
| **Safety flag** | `enable_delete` exists | No equivalent flag |
| **Risk if deleted** | 💀 Critical - can delete many resources | ✅ Typically safe to rebuild |


- **✅ How to Delete a Compartment with Terraform**

If you're certain you want `terraform destroy` to delete the compartment:

Add `enable_delete = true`

```tf
resource "oci_identity_compartment" "flipkart_cmp" {
  compartment_id = var.parent_cmp_id
  name           = var.cmp_name
  description    = var.cmp_description
  enable_delete  = true   # ✅ This enables deletion
}
```










