# project structure

```txt
flipkart
├── environment
│   └── dev
│       ├── compartment
│       │   ├── data.tf
│       │   ├── locals.tf
│       │   ├── main.tf
│       │   ├── outputs.tf
│       │   ├── provider.tf -> /home/debayan/Desktop/flipkart/provider/provider.tf
│       │   ├── terraform.tfstate
│       │   ├── terraform.tfstate.backup
│       │   ├── terraform.tfvars
│       │   └── variables.tf
│       └── networking
│           ├── data.tf
│           ├── gateways.auto.tfvars
│           ├── locals.tf
│           ├── main.tf
│           ├── outputs.tf
│           ├── provider.tf -> /home/debayan/Desktop/flipkart/provider/provider.tf
│           ├── route_rules.auto.tfvars
│           ├── route_tables.auto.tfvars
│           ├── security_lists.auto.tfvars
│           ├── security_rules.auto.tfvars
│           ├── subnets.auto.tfvars
│           ├── terraform.tfstate
│           ├── terraform.tfstate.backup
│           ├── variables.tf
│           └── vcns.auto.tfvars
├── global
│   └── compartment
│       ├── main.tf
│       ├── outputs.tf
│       ├── provider.tf -> /home/debayan/Desktop/flipkart/provider/provider.tf
│       ├── terraform.tfstate
│       ├── terraform.tfvars
│       └── variables.tf
├── modules
│   ├── compartment
│   │   ├── compartment_module.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   └── networking
│       ├── gw
│       │   └── igw
│       │       ├── igw_module.tf
│       │       ├── outputs.tf
│       │       └── variables.tf
│       ├── rt
│       │   ├── outputs.tf
│       │   ├── rt_module.tf
│       │   └── variables.tf
│       ├── sl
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
├── provider
│   └── provider.tf
└── secrets
    └── api_private_key.pem
```




---



# create compartment

1. `modules/compartment`

a. ***compartment_module.tf***
```tf
resource "oci_identity_compartment" "compartment" {

  compartment_id = var.parent_cmp_id
  name           = var.cmp_name
  description    = var.cmp_description
  enable_delete  = var.cmp_enable_delete
}
```

b. ***outputs.tf***
```tf
output "cmp_id" {
  value = oci_identity_compartment.compartment.id
}
```

c. ***variables.tf***
```tf
variable "parent_cmp_id" {
  type = string
}

variable "cmp_name" {
  type = string
}

variable "cmp_description" {
  type = string
}

variable "cmp_enable_delete" {
  type = bool
  default = true
}
```


2. `global/compartment`


a. ***main.tf***
```tf
module "compartment" {
  source = "../../modules/compartment"

  parent_cmp_id   = var.parent_cmp_id
  cmp_name        = var.cmp_name
  cmp_description = var.cmp_description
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

variable "parent_cmp_id" {
  type = string
}
```

c. ***outputs.tf***
```tf
output "app_cmp_id" {
  value = module.compartment.cmp_id
}
```

d. ***terraform.tfvars***
```tf
parent_cmp_id = "ocid1.compartment.oc1..aaaaaaaafmr7kjhvuqp3iiooxuwft7lsvqfmuq4nxfdex6jf326vce4ur4ua"
cmp_name = "flipkart_cmp"
cmp_description = "Compartment for flipkart_cmp workload resources managed under St_practise1 compartment."
```



3. `environment/dev/compartment`


a. ***main.tf***
```tf
module "cmp" {
  source = "../../../modules/compartment"

  parent_cmp_id   = local.compartment_ids["app_cmp"]
  cmp_name        = var.cmp_name
  cmp_description = var.cmp_description
}

module "sub_cmps" {
  source = "../../../modules/compartment"

  for_each = var.sub_cmps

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

variable "sub_cmps" {
  type = map(object({
    cmp_name        = string
    cmp_description = string
  }))
}
```

c. ***outputs.tf***
```tf
output "dev_cmp_ids" {
  value = {
    for key, value in module.sub_cmps : key => value.cmp_id
  }
}
```

d. ***data.tf***
```tf
data "terraform_remote_state" "app_compartment" {
  backend = "local"

  config = {
    path = "/home/debayan/Desktop/flipkart/global/compartment/terraform.tfstate"
  }
}
```

e. ***locals.tf***
```tf
locals {
  compartment_ids = {
    "app_cmp"  = data.terraform_remote_state.app_compartment.outputs.app_cmp_id
  }
}
```

f. ***terraform.tfvars***
```tf
cmp_name        = "flipkart_dev_cmp"
cmp_description = "Development compartment for Flipkart workload resources."

sub_cmps = {
  "flipkart_dev_compute_storage_cmp_key" = {
    cmp_name        = "flipkart_dev_compute_storage_cmp"
    cmp_description = "Development compartment for Flipkart compute and storage resources."
  }

  "flipkart_dev_networking_cmp_key" = {
    cmp_name        = "flipkart_dev_networking_cmp"
    cmp_description = "Development compartment for Flipkart networking resources."
  }
}
```


4. `init``plan``apply``fmt`

***fmt***

<img width="816" height="197" alt="image" src="https://github.com/user-attachments/assets/2631bf97-799b-4713-b025-2cebf1bf4e19" />

***init***

<img width="1003" height="501" alt="image" src="https://github.com/user-attachments/assets/065885fc-545d-4194-8b3f-c10feaa05f18" />

***plan***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/478281a5-ca3f-42c1-80d0-9a16ab9ab736" />

***apply***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3c25b137-b553-4725-81d2-58a7b3c319ed" />

***console***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5b399f59-13aa-4d58-b2d2-9bf90ceb7301" />









---





# create network

1. `modules/networking/vcn`

a. ***vcn_module.tf***
```tf
resource "oci_core_vcn" "vcn" {
  
  cidr_blocks                      = var.vcn_cidr_blocks
  compartment_id                   = var.vcn_cmp_id
  display_name                     = var.vcn_display_name
}
```

b. ***variables.tf***
```tf
variable "vcn_display_name" {
  type = string
}

variable "vcn_cidr_blocks" {
  type = list(string)
}

variable "vcn_cmp_id" {
  type = string
}
```

c. ***outputs.tf***
```tf
output "vcn_id" {
  value = oci_core_vcn.vcn.id
}
```


2. `modules/networking/subnet`


a. ***subnet_module.tf***
```tf
resource "oci_core_subnet" "subnet" {

  cidr_block     = var.subnet_cidr_block
  compartment_id = var.subnet_cmp_id
  vcn_id         = var.subnet_vcn_id

  display_name      = var.subnet_display_name
  route_table_id    = var.subnet_route_table_id
  security_list_ids = var.subnet_security_list_ids

  prohibit_public_ip_on_vnic = var.subnet_prohibit_public_ip_on_vnic

}
```

b. ***variables.tf***
```tf
variable "subnet_cidr_block" {
  type = string
}

variable "subnet_cmp_id" {
  type = string
}

variable "subnet_vcn_id" {
  type = string
}

variable "subnet_display_name" {
  type = string
}

variable "subnet_route_table_id" {
  type    = string
  default = null
}

variable "subnet_security_list_ids" {
  type    = list(string)
  default = null
}

variable "subnet_prohibit_public_ip_on_vnic" {
  type = bool
}
```

c. ***outputs.tf***
```tf
output "subnet_id" {
  value = oci_core_subnet.subnet.id
}
```

3. `modules/networking/sl`

a. ***sl_module.tf***
```tf
resource "oci_core_security_list" "security_list" {

  compartment_id = var.sl_cmp_id
  vcn_id         = var.sl_vcn_id

  display_name = var.sl_display_name

  dynamic "egress_security_rules" {

    for_each = var.egress_security_rules == null ? [] : var.egress_security_rules

    content {

      destination      = egress_security_rules.value.destination
      protocol         = egress_security_rules.value.protocol
      destination_type = egress_security_rules.value.destination_type

      description = egress_security_rules.value.description

      dynamic "icmp_options" {

        for_each = egress_security_rules.value.icmp_options == null ? [] : [egress_security_rules.value.icmp_options]

        content {
          type = icmp_options.value.type
        }

      }

      dynamic "tcp_options" {

        for_each = egress_security_rules.value.tcp_options == null ? [] : [egress_security_rules.value.tcp_options]

        content {
          max = tcp_options.value.destination_port_range.max
          min = tcp_options.value.destination_port_range.min

          dynamic "source_port_range" {

            for_each = tcp_options.value.source_port_range == null ? [] : [tcp_options.value.source_port_range]

            content {
              max = source_port_range.value.max
              min = source_port_range.value.min
            }

          }
        }

      }
    }
  }

  dynamic "ingress_security_rules" {

    for_each = var.ingress_security_rules == null ? [] : var.ingress_security_rules

    content {

      source_type = ingress_security_rules.value.source_type
      protocol    = ingress_security_rules.value.protocol
      source      = ingress_security_rules.value.source

      description = ingress_security_rules.value.description

      dynamic "icmp_options" {

        for_each = ingress_security_rules.value.icmp_options == null ? [] : [ingress_security_rules.value.icmp_options]

        content {
          type = icmp_options.value.type
        }
      }


      dynamic "tcp_options" {

        for_each = ingress_security_rules.value.tcp_options == null ? [] : [ingress_security_rules.value.tcp_options]

        content {

          max = tcp_options.value.destination_port_range.max
          min = tcp_options.value.destination_port_range.min

          dynamic "source_port_range" {

            for_each = tcp_options.value.source_port_range == null ? [] : [tcp_options.value.source_port_range]

            content {

              max = source_port_range.value.max
              min = source_port_range.value.min
            }
          }
        }
      }
    }
  }
}

```

b. ***variables.tf***
```tf
variable "sl_cmp_id" {
  type = string
}

variable "sl_vcn_id" {
  type = string
}

variable "sl_display_name" {
  type = string
}

variable "egress_security_rules" {
  type = list(object({
    destination      = string
    protocol         = string
    destination_type = string
    description      = optional(string)

    icmp_options = optional(object({
      type = string
    }))

    tcp_options = optional(object({

      destination_port_range = object({
        max = string
        min = string
      })

      source_port_range = optional(object({
        max = string
        min = string
      }))
    }))
  }))

  default = []
}

variable "ingress_security_rules" {
  type = list(object({
    source_type = string
    protocol    = string
    source      = string
    description = optional(string)

    icmp_options = optional(object({
      type = string
    }))

    tcp_options = optional(object({

      destination_port_range = object({
        max = string
        min = string
      })

      source_port_range = optional(object({
        max = string
        min = string
      }))
    }))
  }))

  default = []
}
```

c. ***outputs.tf***
```tf
output "sl_id" {
  value = oci_core_security_list.security_list.id
}
```


4. `modules/networking/rt`

a. ***rt_module.tf***
```tf
resource "oci_core_route_table" "route_table" {

  compartment_id = var.rt_cmp_id
  vcn_id         = var.rt_vcn_id
  display_name   = var.rt_display_name

  dynamic "route_rules" {

    for_each = var.route_rules == null ? [] : var.route_rules

    content {

      network_entity_id = route_rules.value.network_entity_id
      cidr_block        = route_rules.value.cidr_block
      destination       = route_rules.value.destination
      destination_type  = route_rules.value.destination_type

      description = route_rules.value.description

    }
  }
}
```

b. ***variables.tf***
```tf
variable "rt_cmp_id" {
  type = string
}

variable "rt_vcn_id" {
  type = string
}

variable "rt_display_name" {
  type = string
}

variable "route_rules" {
  type = list(object({
    network_entity_id = string
    cidr_block        = string
    destination       = string
    destination_type  = string

    description = optional(string)
  }))
}
```

c. ***outputs.tf***
```tf
output "rt_id" {
  value = oci_core_route_table.route_table.id
}
```


5. `modules/networking/gw/igw`

a. ***igw_module.tf***
```tf
resource "oci_core_internet_gateway" "internet_gateway" {

  compartment_id = var.igw_cmp_id
  vcn_id         = var.igw_vcn_id
  display_name   = var.igw_display_name
  enabled        = true
}
```

b. ***variables.tf***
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

c. ***outputs.tf***
```tf
output "igw_id" {
  value = oci_core_internet_gateway.internet_gateway.id
}
```



6. `environment/dev/networking`


a. ***main.tf***
```tf
module "vcn" {
  source = "../../../modules/networking/vcn"

  for_each = var.vcns

  vcn_cidr_blocks  = each.value.cidr_blocks
  vcn_cmp_id       = local.compartment_ids[each.value.cmp_key]
  vcn_display_name = each.value.display_name
}

module "sl" {
  source = "../../../modules/networking/sl"

  for_each = var.sls

  sl_cmp_id       = local.compartment_ids[each.value.cmp_key]
  sl_vcn_id       = module.vcn[each.value.vcn_key].vcn_id
  sl_display_name = each.value.display_name

  egress_security_rules  = try(var.egress_security_rules[each.value.egress_security_rules_key] , null)
  ingress_security_rules = try(var.ingress_security_rules[each.value.ingress_security_rules_key] , null)
}

module "igw" {
  source = "../../../modules/networking/gw/igw"

  for_each = var.igws

  igw_cmp_id       = local.compartment_ids[each.value.cmp_key]
  igw_display_name = each.value.display_name
  igw_vcn_id       = module.vcn[each.value.vcn_key].vcn_id
}

module "rt" {
  source = "../../../modules/networking/rt"

  for_each = var.rts

  rt_cmp_id       = local.compartment_ids[each.value.cmp_key]
  rt_vcn_id       = module.vcn[each.value.vcn_key].vcn_id
  rt_display_name = each.value.display_name

  route_rules = try([
    for rule in var.route_rules[each.value.route_rules_key] : {

      cidr_block       = rule.cidr_block
      destination      = rule.destination
      destination_type = rule.destination_type

      network_entity_id = local.gateway_inventory[rule.gw_type][rule.gw_key]

      description = rule.description

    }
  ], null)
}

module "subnet" {
  source = "../../../modules/networking/subnet"

  for_each = var.subnets

  subnet_vcn_id       = module.vcn[each.value.vcn_key].vcn_id
  subnet_cmp_id       = local.compartment_ids[each.value.cmp_key]
  subnet_display_name = each.value.display_name
  subnet_cidr_block   = each.value.cidr_block

  subnet_route_table_id = try(module.rt[each.value.rt_key].rt_id , null)
  subnet_security_list_ids = try([
    for key in each.value.sl_keys : module.sl[key].sl_id
  ] , null)

  subnet_prohibit_public_ip_on_vnic = each.value.subnet_prohibit_public_ip_on_vnic
}
```

b. ***variables.tf***
```tf
variable "vcns" {
  type = map(object({
    display_name = string
    cidr_blocks  = list(string)
    cmp_key       = string
  }))
}

variable "sls" {
  type = map(object({
    cmp_key       = string
    vcn_key      = string
    display_name = string

    egress_security_rules_key  = optional(string)
    ingress_security_rules_key = optional(string)
    }
    )
  )
}

variable "egress_security_rules" {
  type = map(list(object({
    destination      = string
    protocol         = string
    destination_type = string
    description      = optional(string)

    icmp_options = optional(object({
      type = string
    }))

    tcp_options = optional(object({

      destination_port_range = object({
        max = string
        min = string
      })

      source_port_range = optional(object({
        max = string
        min = string
      }))
    }))
  })))

  default = null
}

variable "ingress_security_rules" {
  type = map(list(object({
    source_type = string
    protocol    = string
    source      = string
    description = optional(string)

    icmp_options = optional(object({
      type = string
    }))

    tcp_options = optional(object({

      destination_port_range = object({
        max = string
        min = string
      })

      source_port_range = optional(object({
        max = string
        min = string
      }))
    }))
  })))

  default = null
}

variable "igws" {
  type = map(object({
    cmp_key       = string
    display_name = string
    vcn_key      = string
  }))
}

variable "rts" {
  type = map(object({
    cmp_key          = string
    vcn_key         = string
    display_name    = string
    route_rules_key = optional(string)
  }))
}

variable "route_rules" {
  type = map(list(object({
    gw_type           = string
    gw_key            = string

    cidr_block       = string
    destination      = string
    destination_type = string

    description = optional(string)
  })))

  default = null
}

variable "subnets" {
  type = map(object({
    display_name = string
    cidr_block   = string
    vcn_key      = string
    cmp_key       = string

    rt_key  = optional(string)
    sl_keys = optional(list(string))

    subnet_prohibit_public_ip_on_vnic = bool
  }))
}
```

c. ***outputs.tf***
```tf
output "subnet_ids" {
  value = {
    for key, val in module.subnet : key => {
      id = val.subnet_id 
    }
  }
}
```

d. ***data.tf***
```tf
data "terraform_remote_state" "dev_compartments" {
  backend = "local"

  config = {
    path = "/home/debayan/Desktop/flipkart/environment/dev/compartment/terraform.tfstate"
  }
}
```

e. ***locals.tf***
```tf
locals {
  gateway_inventory = {

    # Loops through ALL igws and builds a complete dictionary of keys and IDs
    "igw" = { for k, v in module.igw : k => v.igw_id }
  }

  compartment_ids = data.terraform_remote_state.dev_compartments.outputs.dev_cmp_ids
  
}
```

f. ***vcns.auto.tfvars***
```tf
vcns = {
  "flipkart_vcn1_key" = {
    cidr_blocks  = ["10.0.0.0/16"]
    cmp_key       = "flipkart_dev_networking_cmp_key"
    display_name = "flipkart_vcn1"
  }
}
```

g. ***subnets.tf***
```tf
subnets = {
  "flipkart_vcn1_public_subnet_key" = {
    cmp_key                           = "flipkart_dev_networking_cmp_key"
    display_name                      = "flipkart_vcn1_public_subnet"
    cidr_block                        = "10.0.1.0/24"
    vcn_key                           = "flipkart_vcn1_key"
    rt_key                            = "flipkart_vcn1_public_subnet_rt_key"
    sl_keys                           = ["flipkart_vcn1_public_subnet_sl_key"]
    subnet_prohibit_public_ip_on_vnic = false # Allows public IPs on this tier
  }
}
```

h. ***security_lists.auto.tfvars***
```tf
sls = {
  "flipkart_vcn1_public_subnet_sl_key" = {
    cmp_key       = "flipkart_dev_networking_cmp_key"
    display_name = "flipkart_public_subnet_sl"
    vcn_key      = "flipkart_vcn1_key"
  }
}
```

i. ***security_rules.auto.tfvars***


j. ***route_tables.auto.tfvars***
```tf
rts = {
  "flipkart_vcn1_public_subnet_rt_key" = {
    cmp_key       = "flipkart_dev_networking_cmp_key"
    display_name = "flipkart_public_subnet_rt"
    vcn_key      = "flipkart_vcn1_key"
  }
}
```

k. ***route_rules.auto.tfvars***

l. ***gateways.auto.tfvars***
```tf
igws = {
  "flipkart_vcn1_igw1_key" = {
    cmp_key      = "flipkart_dev_networking_cmp_key"
    display_name = "flipkart_igw1"
    vcn_key      = "flipkart_vcn1_key"
  }
}
```


7. `init``plan``apply``fmt`

***fmt***

<img width="766" height="239" alt="image" src="https://github.com/user-attachments/assets/32b660b5-8a78-44c8-a797-32e6de196d51" />

***init***

<img width="997" height="511" alt="image" src="https://github.com/user-attachments/assets/ca701bb6-6e09-445a-837c-6b71f8172ec0" />

***plan***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f2952327-e436-41fc-ac46-0b7974e14d71" />

***apply***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ec02d7b5-e90f-4405-94cc-9cc87479293e" />

***console***

<img width="1359" height="398" alt="image" src="https://github.com/user-attachments/assets/6608e06a-c8d3-4f18-b492-87e23d4a68cf" />
<img width="1358" height="459" alt="image" src="https://github.com/user-attachments/assets/9f85bacd-36d9-47e6-bfe6-bab8479457c3" />
<img width="1366" height="316" alt="image" src="https://github.com/user-attachments/assets/c5eac6e9-911c-4b90-bb3f-fd0720901d3e" />
<img width="1366" height="507" alt="image" src="https://github.com/user-attachments/assets/f4ca3b5f-9793-4afb-9631-5b91ad09406e" />
<img width="1366" height="507" alt="image" src="https://github.com/user-attachments/assets/af176f7a-c1e3-4476-b13e-3904ee87f9a5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e7a32141-7c22-4ac2-81c8-717feb15ded6" />






