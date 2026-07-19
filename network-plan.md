# OCI Networking Design Question

You are designing the networking for a **new Spoke VCN** in Oracle Cloud Infrastructure (OCI).

The Network Team has allocated **10.0.0.0/16** exclusively for all OCI networking. This is the **maximum address space (hard limit)** available for OCI, and **not all of it should be consumed by a single Spoke VCN**, as additional Spoke VCNs will need to be created in the future.

The **Hub VCN** already exists and uses the CIDR block:

- **Hub VCN:** `10.0.0.0/24`

Your task is to design the IP addressing for **one Spoke VCN** while ensuring **no CIDR overlap** with the Hub VCN or any future Spoke VCNs.

**Requirements**

1. Create a **Spoke VCN** with enough IP address space to support approximately **256 IP addresses**.
2. Within the Spoke VCN, create:
   - **Application Private Subnet** capable of hosting **60 instances**.
   - **Future Subnet 1** capable of hosting **30 IP addresses**.
   - **Future Subnet 2** capable of hosting **20 IP addresses**.
3. Create the required **Route Tables**, but **do not add any route rules** at this stage.
4. Ensure:
   - The Spoke VCN CIDR **does not overlap** with the existing Hub VCN (`10.0.0.0/24`).
   - The design leaves sufficient address space within the reserved `10.0.0.0/16` range for additional Spoke VCNs in the future.
   - No CIDR overlap occurs anywhere in the design.