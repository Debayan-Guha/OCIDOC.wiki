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
