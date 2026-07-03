# Create project Structure 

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





---






# create networking

1. `/modules/networking`

a. ***vcn_module.tf***

```tf
resource "oci_core_vcn" "generated_oci_core_vcn" {
  compartment_id = var.vcn_cmp_id
  cidr_blocks    = var.vcn_cidr_blocks
  display_name   = var.vcn_display_name
  dns_label      = var.vcn_dns_label
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c892b5a8-1d46-4d7f-b749-ee649db82cb7" />


b. ***subnet_module.tf***

```tf
resource "oci_core_subnet" "generated_oci_core_subnet" {
  compartment_id = var.subnet_cmp_id
  vcn_id         = var.subnet_vcn_id
  cidr_block     = var.subnet_cidr_block
  display_name   = var.subnet_display_name
  dns_label      = var.subnet_dns_label
  prohibit_public_ip_on_vnic   = var.subnet_prohibit_public_ip_on_vnic
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/db1a7145-51a0-43a5-bafd-ce51fb426700" />

c. ******







---





# create compute

1. `/modules/compute`

a. ***instance_module.tf***

```tf
resource "oci_core_instance" "generated_oci_core_instance" {
	agent_config {
		is_management_disabled = "false"
		is_monitoring_disabled = "false"
		plugins_config {
			desired_state = "DISABLED"
			name = "WebLogic Management Service"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Vulnerability Scanning"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Oracle Java Management Service"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "OS Management Hub Agent"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Management Agent"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Fleet Application Management Service"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Custom Logs Monitoring"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Compute RDMA GPU Monitoring"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Compute Instance Run Command"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Compute Instance Monitoring"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Compute HPC RDMA Auto-Configuration"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Compute HPC RDMA Authentication"
		}
		plugins_config {
			desired_state = "ENABLED"
			name = "Cloud Guard Workload Protection"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Block Volume Management"
		}
		plugins_config {
			desired_state = "DISABLED"
			name = "Bastion"
		}
	}
	availability_config {
		recovery_action = "RESTORE_INSTANCE"
	}
	availability_domain = var.instance_availability_domain
	compartment_id = var.instance_compartment_id
	create_vnic_details {
		assign_ipv6ip = "false"
		assign_private_dns_record = "true"
		assign_public_ip = var.instance_assign_public_ip
		subnet_id = var.instance_subnet_id
	}
	display_name = var.instance_display_name
	instance_options {
		are_legacy_imds_endpoints_disabled = "true"
	}
	is_pv_encryption_in_transit_enabled = "true"
	metadata = {
		"ssh_authorized_keys" = var.instance_ssh_authorized_keys
	}
	platform_config {
		is_symmetric_multi_threading_enabled = "true"
		type = "AMD_VM"
	}
	shape = "VM.Standard.E5.Flex"
	shape_config {
		memory_in_gbs = var.instance_memory_in_gbs
		ocpus = var.instance_ocpus
	}
	source_details {
		boot_volume_size_in_gbs = var.instance_boot_volume_size_in_gbs
		boot_volume_vpus_per_gb = "10"
		source_id = "ocid1.image.oc1.eu-frankfurt-1.aaaaaaaaoiwaatpf6sjtuhyoupgloykq72wydgv2u36q6wqqjxke5vkwmyzq"
		source_type = "image"
	}
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/55c5629a-5410-487d-909b-5e5c9b2f6952" />


b. ***variables.tf***

```tf
variable "instance_availability_domain" {
  type        = string
  description = "The availability domain for the instance"
}

variable "instance_compartment_id" {
  type        = string
  description = "The OCID of the compartment where the instance will be created"
}

variable "instance_assign_public_ip" {
  type        = bool
  description = "Whether to assign a public IP to the instance"
}

variable "instance_subnet_id" {
  type        = string
  description = "The OCID of the subnet where the instance will be attached"
}

variable "instance_display_name" {
  type        = string
  description = "The display name for the instance"
}

variable "instance_ssh_authorized_keys" {
  type        = string
  description = "The SSH public keys to be injected into the instance"
}

variable "instance_memory_in_gbs" {
  type        = number
  description = "Memory in GB for the instance"
}

variable "instance_ocpus" {
  type        = number
  description = "Number of OCPUs for the instance"
}

variable "instance_boot_volume_size_in_gbs" {
  type        = number
  default     = 50
  description = "Boot volume size in GB"
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fe9d8077-f62d-46c6-812a-13897b3b3591" />


c. ***outputs.tf***

```tf
output "instance_id" {
  value = oci_core_instance.generated_oci_core_instance.id
  description = "The OCID of the created instance"
}

output "instance_public_ip" {
  value = oci_core_instance.generated_oci_core_instance.public_ip
  description = "The public IP address of the instance"
}

output "instance_private_ip" {
  value = oci_core_instance.generated_oci_core_instance.private_ip
  description = "The private IP address of the instance"
}
```


2. `/secrets`

a. ***flipkart_vm_public_key.pem***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d92d5934-8c01-4dad-91ee-e8907f66551c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ef583f8d-091c-4bc5-a192-4d51d22a1255" />


3. `/environment/dev/compute`

a. ***main.tf***

```tf
module "flipkart_vm1" {
  source = "/home/debayanguh/flipkart/modules/compute"

  instance_availability_domain = "Xmsk:EU-FRANKFURT-1-AD-1"
  instance_compartment_id      = data.oci_identity_compartment.flipkart_compute_and_storage_cmp.id
  instance_assign_public_ip    = true
  instance_subnet_id           = "ocid1.subnet.oc1.eu-frankfurt-1.aaaaaaaanpdzghfz65cvfy5ufwy4u3s52gfvduovltayljezkoj7rurcjkaq"
  instance_display_name        = "flipkart_vm1"
  instance_ssh_authorized_keys = file("/home/debayanguh/flipkart/secrets/flipkart_vm_public_key.pem")
  instance_memory_in_gbs       = 12
  instance_ocpus               = 1
  instance_boot_volume_size_in_gbs = 60
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7801e067-9ec9-4b00-94ef-fd9b6879323b" />


b. ***data.tf***

- `terraform_remote_state` - The `terraform_remote_state` data source allows one Terraform configuration to read **outputs** from the state file of another Terraform configuration. It is commonly used to share information (such as compartment IDs, VCN IDs, subnet IDs, etc.) between independent Terraform projects.

- Backend Types

| Backend | Used For | Common Usage |
|---------|----------|--------------|
| `local` | Stores the Terraform state on the local machine. | Labs, learning, local development, and small projects. |
| `oci` | Stores the Terraform state in an OCI Object Storage bucket. | Production OCI environments and team collaboration. |
| `s3` | Stores the Terraform state in an Amazon S3 bucket. | AWS environments and multi-cloud organizations. |
| `azurerm` | Stores the Terraform state in Azure Storage Accounts. | Microsoft Azure environments. |
| `gcs` | Stores the Terraform state in Google Cloud Storage. | Google Cloud Platform (GCP) environments. |
| `http` | Retrieves and stores the Terraform state using an HTTP/HTTPS endpoint. | Custom remote state services, GitLab, Artifactory, and other self-hosted backends. |
| `remote` | Stores the Terraform state in Terraform Cloud or Terraform Enterprise. | Enterprise teams, remote execution, collaboration, and state locking. |

```tf
data "terraform_remote_state" "compartment" {
  backend = "local"
  
  config = {
    path = "/home/debayanguh/flipkart/global/compartment/terraform.tfstate"
  }
}

data "oci_identity_compartment" "flipkart_compute_and_storage_cmp" {
  id = data.terraform_remote_state.compartment.outputs.flipkart.flipkart_compute_and_storage_cmp_id
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/42903b61-da14-425c-8a8d-152071f75489" />



c. ***provider.tf***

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
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/de9a4bf5-d7f0-4313-8086-e1be9fdf8824" />



d. ***`init` `plan` `apply`***

```bash
terraform init
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e66c9976-e6d7-4465-9c6f-fa1523cab759" />

```bash
terraform plan
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e97f7fc7-4c74-4c9b-b9a3-31a41197fa93" />


```bash
terraform apply
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/27f0d3c5-4d05-42e7-ac0c-e7d4cf390c01" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/886e9f87-5ec2-43bf-82bf-497e2d9c7109" />


e. ***`destroy`***

```bash
terraform destroy
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/24cd1c89-10ee-48fd-91be-8ababcfd979e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2c05a7b6-52e2-40c8-878a-74507ff789e6" />












