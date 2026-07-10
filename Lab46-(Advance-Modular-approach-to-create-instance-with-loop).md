**project structure**
```txt
flipkart
├── environment
│   └── dev
│       ├── compartment
│       │   ├── data.tf
│       │   ├── main.tf
│       │   ├── outputs.tf
│       │   ├── provider.tf
│       │   ├── terraform.tfstate
│       │   ├── terraform.tfstate.backup
│       │   ├── terraform.tfvars
│       │   └── variables.tf
│       ├── compute
│       │   ├── data.tf
│       │   ├── main.tf
│       │   ├── provider.tf
│       │   ├── terraform.tfstate
│       │   ├── terraform.tfstate.backup
│       │   ├── terraform.tfvars
│       │   └── variables.tf
│       └── networking
│           ├── architecture.md
│           ├── data.tf
│           ├── flipkart_dev_vcn1.tf
│           ├── outputs.tf
│           ├── provider.tf
│           ├── route_rules.auto.tfvars
│           ├── security_list_rules.auto.tfvars
│           ├── terraform.tfstate
│           ├── terraform.tfstate.backup
│           ├── terraform.tfvars
│           └── variables.tf
├── global
│   └── compartment
│       ├── main.tf
│       ├── outputs.tf
│       ├── provider.tf
│       ├── terraform.tfstate
│       ├── terraform.tfstate.backup
│       ├── terraform.tfvars
│       └── variables.tf
├── modules
│   ├── compartment
│   │   ├── compartment_module.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   ├── compute
│   │   ├── instance_module.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   └── networking
│       ├── gateway
│       │   ├── igw
│       │   │   ├── igw_module.tf
│       │   │   ├── outputs.tf
│       │   │   └── variables.tf
│       │   └── ngw
│       │       ├── ngw_module.tf
│       │       ├── outputs.tf
│       │       └── variables.tf
│       ├── route_table
│       │   ├── outputs.tf
│       │   ├── rt_module.tf
│       │   └── variables.tf
│       ├── security_list
│       │   ├── outputs.tf
│       │   ├── sl_module.tf
│       │   └── variables.tf
│       ├── subnet
│       │   ├── outputs.tf
│       │   ├── subnet_module.tf
│       │   └── variables.tf
│       └── vcn
│           ├── outputs.tf
│           ├── variables.tf
│           └── vcn_module.tf
└── secrets
    ├── api_private_key.pem
    ├── vm_private_key.key
    └── vm_public_key.pub
```

---


# Create compartment

1. `/environment/dev/compartment`

a. ***main.tf***

```tf
module "cmp" {

  source = "../../../modules/compartment"

  parent_cmp_id   = data.oci_identity_compartment.flipkart_cmp.id
  cmp_name        = var.cmp_name
  cmp_description = var.cmp_description
}

module "sub_cmps" {

  source = "../../../modules/compartment"

  for_each = var.flipkart_dev_sub_cmps

  parent_cmp_id   = module.cmp.cmp_id
  cmp_name        = each.value.cmp_name
  cmp_description = each.value.cmp_description

}
```

b. ***variables.tf***

```tf
variable "cmp_description" {
  type        = string
  description = "The description of the compartment."
}

variable "cmp_name" {
  type        = string
  description = "The name of the compartment."
}

variable "flipkart_dev_sub_cmps" {
  type = map(object({
    cmp_name        = string
    cmp_description = string
  }))
}
```

c. ***terraform.tfvars***

```tf
cmp_name        = "flipkart_dev_cmp"
cmp_description = "Development compartment for Flipkart workload resources."

flipkart_dev_sub_cmps = {
  "flipkart_dev_compute_storage_cmp" = {
    cmp_name        = "flipkart_dev_compute_storage_cmp"
    cmp_description = "Development compartment for Flipkart compute and storage resources."
  }

  "flipkart_dev_networking_cmp" = {
    cmp_name        = "flipkart_dev_networking_cmp"
    cmp_description = "Development compartment for Flipkart networking resources."
  }
}
```

d. ***outputs.tf***

```tf
output "flipkart_dev_cmp_id" {
  value = module.cmp.cmp_id
}

output "flipkart_dev_sub_cmps_ids" {
  value = {
    for k, v in module.sub_cmps :
    k => v.cmp_id
  }
}
```

e. ***provider.tf***

```tf
provider "oci" {
  
  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
  user_ocid        = "ocid1.user.oc1..aaaaaaaacb7wiea2dkt6ao5lxpqyniwlxvuckblhfy5eela7lzhdmqlukkha"
  fingerprint      = "5c:96:57:6b:50:15:ef:bd:d1:e1:06:84:47:d9:d3:ec"
  private_key_path = "/home/debayan/Desktop/flipkart/secrets/api_private_key.pem"
  region           = "eu-frankfurt-1"
  
}
```


2. `/global/compartment`

a. ***main.tf***

```tf
module "cmp" {
  source = "../../modules/compartment"

  parent_cmp_id = var.parent_cmp_id
  cmp_name = var.cmp_name
  cmp_description = var.cmp_description
}
```

b. ***variables.tf***

```tf
variable "parent_cmp_id" {
  type        = string
  description = "The OCID of the parent compartment."
}

variable "cmp_description" {
  type        = string
  description = "The description of the compartment."
}

variable "cmp_name" {
  type        = string
  description = "The name of the compartment."
}
```


c. ***terraform.tfvars***

```tf
parent_cmp_id = "ocid1.compartment.oc1..aaaaaaaafmr7kjhvuqp3iiooxuwft7lsvqfmuq4nxfdex6jf326vce4ur4ua"
cmp_name = "flipkart_cmp"
cmp_description = "Compartment for flipkart_cmp workload resources managed under St_practise1 compartment."
```

d. ***outputs.tf***

```tf
output "flipkart_cmp_id" {
  value = module.cmp.cmp_id
}
```


e. ***provider.tf***

```tf
provider "oci" {
  
  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
  user_ocid        = "ocid1.user.oc1..aaaaaaaacb7wiea2dkt6ao5lxpqyniwlxvuckblhfy5eela7lzhdmqlukkha"
  fingerprint      = "5c:96:57:6b:50:15:ef:bd:d1:e1:06:84:47:d9:d3:ec"
  private_key_path = "/home/debayan/Desktop/flipkart/secrets/api_private_key.pem"
  region           = "eu-frankfurt-1"
  
}
```



---

# Create compute

1. `/environment/dev/compute`

a. ***variables.tf***

```tf
variable "public_instances" {
  type = map(object({
    instance_display_name     = string
    instance_assign_public_ip = bool
    instance_memory_in_gbs    = number
    instance_ocpus            = number
    instance_boot_volume_size_in_gbs = number
  }))
}
```
b. ***main.tf***

```tf
module "public_instance" {

  source = "../../../modules/compute"

  for_each = var.public_instances

  instance_availability_domain = "Xmsk:EU-FRANKFURT-1-AD-1"

  instance_cmp_id = data.oci_identity_compartment.flipkart_dev_compute_storage_cmp.id

  instance_assign_public_ip = each.value.instance_assign_public_ip
  instance_subnet_id        = data.oci_core_subnet.flipkart_dev_vcn1_public_subnet.subnet_id

  instance_display_name = each.value.instance_display_name

  instance_ssh_authorized_keys = file("/home/debayan/Desktop/flipkart/secrets/vm_public_key.pub")

  instance_memory_in_gbs           = each.value.instance_memory_in_gbs
  instance_ocpus                   = each.value.instance_ocpus
  instance_boot_volume_size_in_gbs = each.value.instance_boot_volume_size_in_gbs
}
```

c. ***terraform.tfvars***

```tf
public_instances = {

  vm1 = {
    instance_display_name               = "flipkart_dev-vm1"
    instance_assign_public_ip           = true
    instance_memory_in_gbs              = 6
    instance_ocpus                      = 1
    instance_boot_volume_size_in_gbs    = 50
  }

  vm2 = {
    instance_display_name               = "flipkart_dev-vm2"
    instance_assign_public_ip           = true
    instance_memory_in_gbs              = 8
    instance_ocpus                      = 2
    instance_boot_volume_size_in_gbs    = 100
  }
}
```



d. ***data.tf***

```tf
data "terraform_remote_state" "compartment" {
  backend = "local"
  
  config = {
    path = "/home/debayan/Desktop/flipkart/environment/dev/compartment/terraform.tfstate"
  }
}

data "oci_identity_compartment" "flipkart_dev_compute_storage_cmp" {
  id = data.terraform_remote_state.compartment.outputs.flipkart_dev_sub_cmps_ids["flipkart_dev_compute_storage_cmp"]
}



data "terraform_remote_state" "subnet" {
  backend = "local"
  
  config = {
    path = "/home/debayan/Desktop/flipkart/environment/dev/networking/terraform.tfstate"
  }
}

data "oci_core_subnet" "flipkart_dev_vcn1_public_subnet" {
  subnet_id = data.terraform_remote_state.subnet.outputs.flipkart_dev_vcn1_public_subnet_id
}
```

e. ***provider.tf***

```tf
provider "oci" {
  
  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
  user_ocid        = "ocid1.user.oc1..aaaaaaaacb7wiea2dkt6ao5lxpqyniwlxvuckblhfy5eela7lzhdmqlukkha"
  fingerprint      = "5c:96:57:6b:50:15:ef:bd:d1:e1:06:84:47:d9:d3:ec"
  private_key_path = "/home/debayan/Desktop/flipkart/secrets/api_private_key.pem"
  region           = "eu-frankfurt-1"
  
}
```


2. `/modules/compute`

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
	compartment_id = var.instance_cmp_id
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

b. ***variables.tf***

```tf
variable "instance_availability_domain" {
  type        = string
  description = "The availability domain for the instance"
}

variable "instance_cmp_id" {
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


3. `init` `plan` `apply`

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1ba1c746-82aa-45c1-a2d1-9b43584f56cd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/58285854-ddda-42b4-9e8b-80795582ab25" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7015960a-9bae-4e73-8918-e774921cd566" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0457e453-af31-4afd-bc3f-addb8569c5a1" />




---


# Create Network


1. `/environment/dev/networking`

a. ***flipkart_dev_vcn1.tf***

```tf
# VCN

module "vcn" {

  source = "../../../modules/networking/vcn"

  vcn_cmp_id       = data.oci_identity_compartment.flipkart_dev_networking_cmp.id
  vcn_display_name = var.flipkart_dev_vcn1_display_name
  vcn_cidrs        = var.flipkart_dev_vcn1_cidrs
}

# Internet Gateway

module "igw" {

  source = "../../../modules/networking/gateway/igw"

  igw_cmp_id       = data.oci_identity_compartment.flipkart_dev_networking_cmp.id
  igw_display_name = var.flipkart_dev_vcn1_igw_display_name
  igw_vcn_id       = module.vcn.vcn_id

  depends_on = [
    module.vcn
  ]
}

# Public Route Table

module "rt" {

  source = "../../../modules/networking/route_table"

  rt_cmp_id       = data.oci_identity_compartment.flipkart_dev_networking_cmp.id
  rt_vcn_id       = module.vcn.vcn_id
  rt_display_name = var.flipkart_dev_vcn1_rt_display_name

  rt_route_rules = [
    for rule in var.flipkart_dev_vcn1_rt_route_rules : {
      destination       = rule.destination
      destination_type  = rule.destination_type
      network_entity_id = module.igw.igw_id
    }
  ]

  depends_on = [
    module.vcn,
    module.igw
  ]
}

# Security List

module "public_subnet_sl" {

  source = "../../../modules/networking/security_list"

  sl_cmp_id       = data.oci_identity_compartment.flipkart_dev_networking_cmp.id
  sl_vcn_id       = module.vcn.vcn_id
  sl_display_name = var.flipkart_dev_vcn1_public_subnet_sl_display_name

  sl_ingress_security_rules = var.flipkart_dev_vcn1_public_subnet_sl_ingress_rules
  sl_egress_security_rules  = var.flipkart_dev_vcn1_public_subnet_sl_egress_rules

  depends_on = [
    module.vcn
  ]
}

# Public Subnet

module "public_subnet" {

  source = "../../../modules/networking/subnet"

  subnet_cmp_id = data.oci_identity_compartment.flipkart_dev_networking_cmp.id

  subnet_vcn_id = module.vcn.vcn_id

  subnet_display_name = var.flipkart_dev_vcn1_public_subnet_display_name
  subnet_cidr         = var.flipkart_dev_vcn1_public_subnet_cidr

  subnet_prohibit_public_ip_on_vnic = var.flipkart_dev_vcn1_public_subnet_prohibit_public_ip_on_vnic

  subnet_route_table_id = module.rt.route_table_id

  subnet_security_list_ids = [
    module.public_subnet_sl.sl_id
  ]

  depends_on = [
    module.vcn,
    module.rt,
    module.public_subnet_sl
  ]
}
```

b. ***variables.tf***

```tf
# VCN

variable "flipkart_dev_vcn1_display_name" {
  type = string
}

variable "flipkart_dev_vcn1_cidrs" {
  type = list(string)
}



# Internet Gateway

variable "flipkart_dev_vcn1_igw_display_name" {
  type = string
}



# Route Table

variable "flipkart_dev_vcn1_rt_display_name" {
  type = string
}

variable "flipkart_dev_vcn1_rt_route_rules" {
  type = list(object({
    destination      = string
    destination_type = string
  }))
}



# Public Security List

variable "flipkart_dev_vcn1_public_subnet_sl_display_name" {
  type = string
}

variable "flipkart_dev_vcn1_public_subnet_sl_ingress_rules" {
  type = list(object({
    protocol    = string
    source      = string
    source_type = string

    tcp_options = optional(object({
      min = number
      max = number
    }))

    icmp_options = optional(object({
      type = number
      code = number
    }))
  }))
}

variable "flipkart_dev_vcn1_public_subnet_sl_egress_rules" {
  type = list(any)
}



# Public Subnet

variable "flipkart_dev_vcn1_public_subnet_display_name" {
  type = string
}

variable "flipkart_dev_vcn1_public_subnet_cidr" {
  type = string
}

variable "flipkart_dev_vcn1_public_subnet_prohibit_public_ip_on_vnic" {
  type = bool
}
```

c. ***terraform.tfvars***

```tf
# VCN

flipkart_dev_vcn1_display_name = "flipkart_dev-vcn1"

flipkart_dev_vcn1_cidrs = [
  "10.0.0.0/16"
]



# Internet Gateway

flipkart_dev_vcn1_igw_display_name = "flipkart_dev_vcn1-igw"



# Route Table

flipkart_dev_vcn1_rt_display_name = "flipkart_dev_vcn1-public_rt"



# Public Security List

flipkart_dev_vcn1_public_subnet_sl_display_name = "flipkart_dev_vcn1-public_sl"



# Public Subnet

flipkart_dev_vcn1_public_subnet_display_name = "flipkart_dev_vcn1-public_subnet"

flipkart_dev_vcn1_public_subnet_cidr = "10.0.1.0/24"

flipkart_dev_vcn1_public_subnet_prohibit_public_ip_on_vnic = false
```

d. ***security_list_rules.auto.tfvars***

```tf
flipkart_dev_vcn1_public_subnet_sl_ingress_rules = [

  {
    protocol = "6"

    source = "103.27.141.251/32"

    source_type = "CIDR_BLOCK"

    tcp_options = {
      min = 22
      max = 22
    }
  },

  {
    protocol = "6"

    source = "0.0.0.0/0"

    source_type = "CIDR_BLOCK"

    tcp_options = {
      min = 80
      max = 80
    }
  },

  {
    protocol = "1"

    source = "0.0.0.0/0"

    source_type = "CIDR_BLOCK"

    icmp_options = {
      type = 3
      code = 4
    }
  }

]



flipkart_dev_vcn1_public_subnet_sl_egress_rules = [

  {
    protocol = "all"

    destination = "0.0.0.0/0"

    destination_type = "CIDR_BLOCK"
  }

]
```


e. ***route_rules.auto.tfvars***

```tf
flipkart_dev_vcn1_rt_route_rules = [

  {
    destination      = "0.0.0.0/0"
    destination_type = "CIDR_BLOCK"
  }

]
```

f. ***outputs.tf***

```tf
output "flipkart_dev_vcn1_public_subnet_id" {
  value = module.public_subnet.subnet_id
}
```




2. `/modules/networking`

a. `/gateway/igw`

***igw_module.tf***

```tf
resource "oci_core_internet_gateway" "generated_oci_core_internet_gateway" {


  compartment_id = var.igw_cmp_id
  vcn_id         = var.igw_vcn_id
  display_name   = var.igw_display_name
  enabled        = true
}
```

***outputs.tf***

```tf
output "igw_id" {
  description = "OCID of the Internet Gateway."
  value       = oci_core_internet_gateway.generated_oci_core_internet_gateway.id
}
```

***variables.tf***

```tf
variable "igw_cmp_id" {
  description = "Compartment OCID for the Internet Gateway."
  type        = string
}

variable "igw_display_name" {
  description = "Display name of the Internet Gateway."
  type        = string
}

variable "igw_vcn_id" {
  type = string
}
```



b. `/route_table`

***rt_module.tf***

```tf
resource "oci_core_route_table" "generated_oci_core_route_table" {

  compartment_id = var.rt_cmp_id
  vcn_id         = var.rt_vcn_id
  display_name   = var.rt_display_name

  dynamic "route_rules" {
    for_each = var.rt_route_rules

    content {
      destination       = route_rules.value.destination
      destination_type  = route_rules.value.destination_type
      network_entity_id = route_rules.value.network_entity_id
    }
  }
}


/* # Python Nested Loops
for i in route_tables:           # ← for_each (outer loop)
    for j in route_rules:        # ← dynamic (inner loop)
 */

```

***outputs.tf***

```tf
output "route_table_id" {
  description = "OCID of the route table."
  value       = oci_core_route_table.generated_oci_core_route_table.id
}

```

***variables.tf***

```tf
variable "rt_cmp_id" {
  description = "Compartment OCID for the Route Table."
  type        = string
}

variable "rt_vcn_id" {
  type = string
}

variable "rt_route_rules" {
  description = "List of route rules."

  type = list(object({
    destination      = string
    destination_type = string
    network_entity_id = string
  }))
}

variable "rt_display_name" {
  type = string
}
```


c. `/security_list`

***sl_module.tf***

```tf
resource "oci_core_security_list" "generated_oci_core_security_list" {

  compartment_id = var.sl_cmp_id
  vcn_id         = var.sl_vcn_id
  display_name   = var.sl_display_name

  dynamic "ingress_security_rules" {

    for_each = var.sl_ingress_security_rules

    content {

      protocol    = ingress_security_rules.value.protocol
      source      = ingress_security_rules.value.source
      source_type = try(ingress_security_rules.value.source_type, null)

      dynamic "tcp_options" {

        for_each = try(ingress_security_rules.value.tcp_options, null) == null ? [] : [ingress_security_rules.value.tcp_options]

        content {

          min = tcp_options.value.min
          max = tcp_options.value.max
        }
      }

      dynamic "icmp_options" {

        for_each = try(ingress_security_rules.value.icmp_options, null) == null ? [] : [ingress_security_rules.value.icmp_options]

        content {

          type = icmp_options.value.type
          code = icmp_options.value.code
        }
      }
    }
  }

  dynamic "egress_security_rules" {

    for_each = var.sl_egress_security_rules

    content {

      protocol         = egress_security_rules.value.protocol
      destination      = egress_security_rules.value.destination
      destination_type = try(egress_security_rules.value.destination_type, null)
    }
  }
}
```


***variables.tf***

```tf
variable "sl_cmp_id" {
  description = "Compartment OCID for the Security List."
  type        = string
}

variable "sl_display_name" {
  description = "Display name of the Security List."
  type        = string
}

variable "sl_vcn_id" {
  type = string
}

variable "sl_ingress_security_rules" {
  type = list(object({
    protocol    = string
    source      = string
    source_type = optional(string)

    tcp_options = optional(object({
      min = number
      max = number
    }))

    icmp_options = optional(object({
      type = number
      code = number
    }))
  }))
}

variable "sl_egress_security_rules" {
  description = "Egress security rules."

  type = list(object({
    protocol    = string
    destination = string
  }))
}
```


***outputs.tf***

```tf
output "sl_id" {
  description = "OCID of the Security List."
  value       = oci_core_security_list.generated_oci_core_security_list.id
}
```


d. `/subnet`

***subnet_module.tf***

```tf
resource "oci_core_subnet" "generated_oci_core_subnet" {

  compartment_id = var.subnet_cmp_id
  vcn_id         = var.subnet_vcn_id

  cidr_block   = var.subnet_cidr
  display_name = var.subnet_display_name

  prohibit_public_ip_on_vnic = var.subnet_prohibit_public_ip_on_vnic

  route_table_id = var.subnet_route_table_id

  security_list_ids = var.subnet_security_list_ids
}
```

***variables.tf***

```tf
variable "subnet_cmp_id" {
  description = "Compartment OCID for the Subnet."
  type        = string
}

variable "subnet_display_name" {
  description = "Display name of the Subnet."
  type        = string
}

variable "subnet_vcn_id" {
  type = string
}

variable "subnet_cidr" {
  description = "CIDR block for the Subnet."
  type        = string
}

variable "subnet_prohibit_public_ip_on_vnic" {
  description = "Whether VNICs in the subnet are prohibited from having public IPs."
  type        = bool
}

variable "subnet_route_table_id" {
  description = "Route Table to associate with the subnet."
  type        = string
}

variable "subnet_security_list_ids" {
  description = "List of Security List IDs to associate with the subnet."
  type        = list(string)
}
```

***outputs.tf***

```tf
output "subnet_id" {
  description = "OCID of the Subnet."
  value       = oci_core_subnet.generated_oci_core_subnet.id
}
```



e. `/vcn`

***vcn_module.tf***

```tf
resource "oci_core_vcn" "generated_oci_core_vcn" {

  cidr_blocks    = var.vcn_cidrs
  compartment_id = var.vcn_cmp_id
  display_name   = var.vcn_display_name
}
```

***variables.tf***

```tf
variable "vcn_cmp_id" {
  description = "Compartment OCID where the VCN will be created."
  type        = string
}

variable "vcn_display_name" {
  description = "Display name of the VCN."
  type        = string
}

variable "vcn_cidrs" {
  description = "List of CIDR blocks for the VCN."
  type        = list(string)
}
```

***outputs.tf***

```tf
output "vcn_id" {
  value = oci_core_vcn.generated_oci_core_vcn.id
}
```


3. `init` `plan` `apply`

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a92f503e-78b9-4e9a-a7d5-33e7e24f761d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/15e36b7a-8700-4dff-b5ba-c7bd8e64fa5c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/43d21804-55a6-456a-8f77-76a96ba0f26e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/846d3f76-c480-44e3-9417-fc963149289f" />







