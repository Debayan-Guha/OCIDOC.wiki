# Create project Structure 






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
















