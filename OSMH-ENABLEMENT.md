# What is Patching in OCI?

Patching is the process of applying updates, security fixes, bug fixes, and performance improvements to operating systems and software running on OCI compute instances.

Organizations perform patching regularly to keep servers secure, stable, and compliant with organizational security standards.

## Why Do We Use Patching?

* **Security Enhancement** – Fixes known vulnerabilities and protects systems from security threats.
* **Bug Fixes** – Resolves software defects and operational issues.
* **Performance Improvement** – Improves system stability and overall performance.
* **Compliance Requirements** – Helps meet security and regulatory standards.
* **Feature Updates** – Provides access to new enhancements and supported functionalities.
* **System Reliability** – Reduces the risk of failures caused by outdated packages and software.





# OCI OS Management Hub (OSMH)

In Oracle Cloud Infrastructure (OCI), patching can be automated and centrally managed using **OS Management Hub (OSMH)**. It allows administrators to organize instances into groups, create patch jobs, schedule maintenance windows, monitor patch status, and maintain consistent patch levels across multi-region and hybrid environments.


OSMH supports both **Group-Based Management** and **Individual Instance Management** to accommodate different operational needs:

* **Managed Instance Groups (Group Patching):** You can group instances that share similar roles, environments, or operating systems (for example, grouping all production web servers or database nodes). When you issue a patch command or attach a software source to the group, OSMH automatically applies that patch or configuration across all virtual machines inside that group simultaneously or according to a defined schedule. This guarantees consistency across your fleet and reduces manual effort.
* **Standalone / Individual Instance Management:** For custom, non-standard, or highly critical Virtual Machines that cannot follow a standardized group policy, OSMH allows you to target individual instances directly. You can inspect software packages, schedule maintenance, and trigger patches specifically on a single VM without affecting any other instances in your compartment.









