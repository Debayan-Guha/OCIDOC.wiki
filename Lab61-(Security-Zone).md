# Security Zones in OCI

An **OCI Security Zone** is a designated compartment (or collection of compartments) enforced by Oracle Cloud Infrastructure to ensure that resources automatically comply with Oracle’s security best practices and posture policies.

Once a Security Zone is configured for a compartment, OCI continuously enforces a strict set of security policies. Any operation that violates these policies (such as making a storage bucket public or creating an unencrypted volume) is **automatically blocked**.


## Key Capabilities & Core Benefits

* **Automated Security Enforcement** – Prevents security misconfigurations at creation time rather than detecting and fixing them after deployment.
* **Continuous Policy Auditing** – Constantly monitors resources inside the zone to guarantee ongoing alignment with organizational security baselines.
* **Data Protection & Encryption** – Mandatory Customer-Managed Keys (Vault/KMS) for data encryption across storage and boot volumes.
* **Network Boundary Isolation** – Restricts public access to sensitive compute and database resources, ensuring strictly private connectivity.
* **Integrated Governance** – Works seamlessly with **OCI Security Advisor** and **Cloud Guard** to report, track, and remediate security posture risks.


## Security Zone Policy Guardrails

Security Zones enforce non-bypassable guardrails on resources provisioned within them:

* **No Public Access**: Resources such as Object Storage buckets, Database systems, and Block Volumes cannot be exposed to the public internet.
* **Mandatory Customer-Managed Encryption**: Data at rest must be encrypted using keys managed in OCI Vault (KMS), rather than system-generated default keys.
* **Data Retention & Integrity**: Prevents the deletion or reduction of retention periods on protected backup stores and object storage.
* **Restricted Boot Volume Movement**: Prevents detaching or transferring boot and block volumes outside the security zone boundary.
* **Secure Compute Instances**: Restricts compute instance creation to approved, secure platform images and shapes.


## Key Concepts & Architecture Components

* **Security Zone**: A top-level or child compartment associated with a Security Zone recipe.
* **Security Zone Recipe**: A collection of specific security policies applied to the zone (e.g., Maximum Security Recipe).
* **Security Zone Security Policy**: Individual rules that explicitly allow or deny actions on target OCI resources.
* **Security Advisor**: A built-in wizard interface that assists administrators in deploying fully compliant resources (such as secure VCNs, Compute instances, and Vault keys) directly inside a Security Zone.


## Common Use Cases

* **Production Workloads**: Protecting mission-critical infrastructure from accidental admin misconfigurations.
* **Compliance & Data Privacy**: Ensuring strict compliance with HIPAA, PCI-DSS, SOC 2, or regional data governance standards.
* **Financial & Sensitive Data Hosting**: Storing highly sensitive customer data, databases, and encryption keys in isolated environments.


