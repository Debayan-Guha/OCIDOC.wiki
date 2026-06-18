# What is subnet migration

Subnet migration in Oracle Cloud Infrastructure (OCI) is a process that usually involves moving from an Availability Domain (AD)-Specific subnet to a more flexible Regional subnet. This migration is key for improving high availability and simplifying disaster recovery across ADs within a region 



# Common Migration Scenarios

* **Scenario A:** AD-Specific → Regional Subnet
  - This is the most common migration scenario and is typically performed to modernize existing environments.
  - Regional subnets provide greater flexibility because resources are no longer tied to a specific Availability Domain.
  - Common reasons for this migration include:
    - Improving high availability across Availability Domains.
    - Supporting Regional Load Balancers.
    - Enabling Auto Scaling across multiple Availability Domains.
    - Simplifying disaster recovery and workload placement.

* **Scenario B:** Regional → AD-Specific Subnet
  - This migration is uncommon and is generally required only for legacy applications or specialized workloads with specific Availability Domain requirements.
  - Since AD-specific subnets restrict resources to a single Availability Domain, they offer less flexibility and are not recommended for most modern deployments.









# Steps

* **Step 1:** Pre-Migration Assessment & Planning
  - Before making any changes, understand the current environment and define the scope of the migration.
  - Identify and list all resources in the AD-specific subnet, such as:
    - Compute Instances
    - Load Balancers
    - Databases
    - Functions
    - Block Volumes
  - Document all networking components associated with the subnet:
    - Security Lists
    - Route Tables
    - DHCP Options
    - Network Security Groups (NSGs)
  - Review automation scripts and Infrastructure-as-Code (Terraform) files for references to the `availabilityDomain` attribute.
  - Modify scripts and code to handle `null` values for the `availabilityDomain` attribute, since Regional subnets do not require an AD.
  - Identify all DNS records and Private DNS zones that point to resources in the subnet.
  - Document Dynamic Routing Gateway (DRG) configurations, including:
    - DRG attachments
    - Route tables
    - Import route distributions
  - Verify IAM policies that reference subnet OCIDs or other subnet-related resources.
  - Reduce DNS TTL values to **60 seconds** at least **24 hours before the cutover** to minimize DNS propagation delays.
  - Create full backups of:
    - Block Volumes
    - Databases
  - Schedule the migration during off-peak hours to minimize the impact on users and applications.



* **Step 2:** Target Subnet Preparation
  - Create a new Regional subnet within the same VCN. Unlike an AD-specific subnet, a Regional subnet does not require the `availabilityDomain` attribute during creation.
  - Assign a CIDR block that does not overlap with any existing subnets to avoid IP address conflicts.
  - Configure the networking components of the new subnet to match the existing environment. This includes copying all Security List rules and Route Table entries from the old subnet so that traffic continues to flow as expected.
  - Associate the appropriate DHCP Options with the new subnet to ensure proper DNS resolution and network configuration.
  - Configure additional gateways based on the requirements of the subnet:
    - Use a Service Gateway if private resources need access to Oracle Services Network (OSN), such as Object Storage.
    - Use a NAT Gateway if instances in a private subnet require outbound internet access without being directly exposed to the internet.
  - Since AD-specific and Regional subnets can coexist within the same VCN, the new subnet can be prepared and tested without affecting the existing one.
  - Deploy a test instance in the new subnet and verify that the network configuration works as expected.
  - Validate outbound connectivity to required services such as Object Storage, Container Registry, and other application dependencies.
  - Verify inbound connectivity from expected sources, including other subnets, peered VCNs, and on-premises networks.
  - Confirm that DNS resolution works correctly for resources accessed through peered VCNs and hybrid network connections before proceeding with the migration.



* **Step 3:** Workload Migration
  - Migrate the workloads to the new Regional subnet. Since resources cannot simply be moved between subnets, they typically need to be recreated or reconfigured to use the new subnet.
  - For Compute instances, launch new instances directly in the Regional subnet. Since Regional subnets are not tied to a specific Availability Domain, instances can be deployed in any Availability Domain within the region.
  - Attach the required boot volumes and block volumes, then restore data from backups or clone existing volumes as needed.
  - Install application artifacts, copy configuration files, and update application settings to remove any AD-specific dependencies.
  - For stateful applications and databases, configure replication mechanisms such as Oracle GoldenGate or Data Guard to synchronize data and minimize downtime during migration.
  - Start the application services on the new instances and verify that they function correctly before redirecting production traffic.
  - Recreate or reconfigure other resources, such as Load Balancers, Database Systems, and Functions applications, to use the new Regional subnet.
  - For Load Balancers, configure the same listeners, backend sets, health checks, and SSL certificates as the existing environment.
  - For Database Systems, restore from backups or clones and verify that replication and backup mechanisms are functioning properly.
  - For Functions applications, ensure that the VCN has a Service Gateway configured and update the function configuration with the new subnet information.
  - Deploy test workloads and verify application functionality, database operations, connectivity, and service health before proceeding with the final cutover.
  - Once validation is complete, switch application traffic, DNS records, or connection strings to point to the resources running in the new Regional subnet.




* **Step 4:** Cutover and Validation
  - Once the workloads have been successfully migrated and tested, perform the final cutover to the new Regional subnet.
  - For stateful applications, perform a final synchronization to ensure that all data is up to date before redirecting traffic.
  - Update DNS records, application connection strings, environment variables, and any other configuration settings to point to the resources running in the new subnet.
  - Start application traffic to the new environment and closely monitor logs, metrics, and health checks during the initial transition.
  - Perform end-to-end testing to verify application functionality, API endpoints, authentication mechanisms, and database operations.
  - Validate connectivity from peered VCNs, on-premises networks, and other dependent services.
  - Verify that backup and recovery mechanisms continue to function correctly and compare the performance of the new environment with the pre-migration baseline.





* **Step 5:** Monitoring and Rollback Preparation
  - Maintain the old resources and keep them operational during the initial post-migration period to provide a fallback mechanism in case issues are discovered.
  - Keep DNS TTL values low and maintain rollback procedures that allow traffic and configurations to be reverted quickly if necessary.
  - Continue running database replication mechanisms, such as Data Guard or GoldenGate, until the new environment is considered stable.
  - Define rollback criteria based on application error rates, latency, or other operational thresholds.
  - Monitor application logs, network traffic, database replication status, and system performance for at least 24 to 48 hours after the cutover.
  - Verify that monitoring dashboards, alarms, and automation scripts are functioning correctly with the new resources.
  - Confirm that there are no remaining dependencies on the old subnet before proceeding with decommissioning.




* **Step 6:** Decommissioning and Cleanup
  - After confirming that the new environment is stable and rollback is no longer required, begin decommissioning the old resources.
  - Perform final backups and safely shut down or terminate compute instances, load balancers, databases, and other resources associated with the old AD-specific subnet.
  - Remove obsolete DNS records, Network Security Groups, Security Lists, Route Tables, and any unused networking components.
  - Delete the old AD-specific subnet after verifying that no active resources are still attached to it.
  - Update Terraform modules, Resource Manager stacks, CI/CD pipelines, IAM policies, monitoring dashboards, alarms, and automation scripts to reference the new Regional subnet and resource OCIDs.
  - Archive previous configurations and documentation for future reference.
  - Update network architecture diagrams, operational runbooks, and change management records.
  - Perform a final security review and document lessons learned from the migration process before formally closing the migration activity.






