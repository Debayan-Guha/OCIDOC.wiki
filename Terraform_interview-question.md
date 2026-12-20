## 1. What is Terraform drift in Oracle Cloud Infrastructure (OCI), how does it occur when OCI resources are modified outside Terraform, and how can you detect, understand, and safely resolve the drift using Terraform?

### What is Drift?

Terraform drift occurs when an OCI resource managed by Terraform is changed outside Terraform, such as manually through the OCI Console, OCI CLI, or another automation tool. For example, suppose Terraform creates an OCI Compute Instance with 2 OCPUs and 8 GB of memory. Initially, the Terraform configuration, Terraform state, and actual OCI resource represent the instance with 2 OCPUs and 8 GB of memory. Later, an OCI administrator manually changes the instance through the OCI Console and increases it to 4 OCPUs and 16 GB of memory. The Terraform configuration still contains 2 OCPUs and 8 GB of memory, while the actual OCI resource now has 4 OCPUs and 16 GB of memory. The Terraform state may also still contain the previous values until Terraform refreshes it. This difference between the desired configuration and the actual infrastructure in OCI is called Terraform drift.

### Detection

Terraform drift can be detected by running `terraform plan`. By default, Terraform refreshes its understanding of managed resources by querying the provider, then compares the refreshed information with the desired configuration defined in the `.tf` files. If someone has manually changed an OCI resource outside Terraform, and the changed attributes are observable and managed by the provider, Terraform can identify the difference and show the changes it proposes to make to match the configuration.

For example, suppose Terraform created an OCI Compute Instance with 2 OCPUs and 8 GB of memory. Later, an OCI administrator manually changes the instance through the OCI Console and increases it to 4 OCPUs and 16 GB of memory. The Terraform configuration still contains 2 OCPUs and 8 GB of memory, while the actual OCI resource now has 4 OCPUs and 16 GB of memory. When we run `terraform plan`, Terraform refreshes its information about the instance and compares the actual OCI configuration with the desired configuration in the `.tf` files. The plan can show that the instance has drifted and propose changing it back to 2 OCPUs and 8 GB of memory.

We can also run the following command to inspect differences between the Terraform state and the actual infrastructure without proposing configuration-driven infrastructure changes:

```bash
terraform plan -refresh-only
```

This refresh-only plan shows proposed updates to the Terraform state based on the actual OCI resource. To save those refreshed values to the state, after reviewing the plan, run:

```bash
terraform apply -refresh-only
```

This command only tracks updates to resources **already present in your Terraform state**. If a brand-new resource is added manually in the OCI Console, Terraform will ignore it until you explicitly bring it under management using `terraform import`. It does not modify the actual OCI resource to match the `.tf` configuration, nor does it update the `.tf` configuration to match the OCI resource. Instead, it only updates the Terraform state for resources already tracked by Terraform so that the state reflects their current configuration in OCI.

For example, suppose Terraform created an OCI Compute Instance with 2 OCPUs and 8 GB of memory, and an OCI administrator later scales it manually through the OCI Console to 4 OCPUs and 16 GB of memory. Running `terraform apply -refresh-only` updates the Terraform state file to record the new 4 OCPUs and 16 GB of memory, while leaving the live OCI instance at 4 OCPUs and 16 GB of memory and keeping your `.tf` configuration file at 2 OCPUs and 8 GB of memory. However, if the administrator creates a brand-new Compute Instance directly in the OCI Console, `terraform apply -refresh-only` completely ignores it because it is not yet listed in your state file, meaning you must manually define it in your `.tf` configuration and run `terraform import` to track it.



### Resolve

Run the following command from the directory containing your Terraform configuration:

```bash
terraform plan
```

Review the plan carefully before applying anything. There are two possible situations. If the manual OCI change was not intentional and the Terraform configuration is still the desired source of truth, keep the existing `.tf` configuration and apply the reviewed plan. Terraform will attempt to reconcile the OCI resource with the declared configuration:

```bash
terraform apply
```

If the manual OCI change was intentional and should be retained, update the Terraform configuration to reflect the intended settings. Then run `terraform plan` again to verify the proposed changes and apply them if the plan is correct:

```bash
terraform plan
terraform apply
```

Always review the plan before applying it, because Terraform may propose updates or replacement of resources depending on the resource and the attributes that changed. Also, drift detection is limited to changes that the OCI provider can read and report for the managed resource.

Therefore, `terraform plan` is the usual command to detect drift, while `terraform plan -refresh-only` can be used to inspect state updates based on the actual infrastructure. The correct resolution depends on whether the manual OCI change should be kept or reverted.




## 2. Suppose you accidentally delete the Terraform state file from OCI Object Storage. How would you recover or restore the deleted state file, and what measures would you implement to securely store, protect, and prevent accidental deletion or loss of Terraform state files in OCI?

### Recovering a Deleted Terraform State File

The recovery method depends on whether **Object Versioning** was enabled on the OCI Object Storage bucket and whether local backups exist:

1. **Restore from OCI Object Storage Versioning (Recommended):**
   * If Object Versioning is enabled on the state bucket, deleting the `terraform.tfstate` file does not permanently remove it. Instead, OCI creates a **delete marker** and keeps the previous versions intact.
   * To recover it, open the OCI Console, navigate to your Object Storage bucket, enable the **Show Uncommitted/Previous Versions** toggle, locate the latest valid version before the delete marker, and restore or download it as the active `terraform.tfstate` object.

2. **Restore from Local Cache or Backups:**
   * If versioning was disabled, check the workstation or CI/CD runner where `terraform apply` was last executed. Terraform often maintains a local backup file (`terraform.tfstate.backup`) or a cached state copy inside the hidden `.terraform/terraform.tfstate` directory.
   * Upload that valid state file back to the OCI Object Storage bucket using the OCI CLI or Console:
     ```bash
     oci os object put --bucket-name <tf-state-bucket> --file terraform.tfstate --name terraform.tfstate
     ```
   * Once uploaded, run `terraform plan -refresh-only` followed by `terraform apply -refresh-only` to synchronize the restored state with any recent changes in OCI.

3. **Rebuild State via `terraform import` (Last Resort):**
   * If neither bucket versioning nor local backups exist, you must recreate the state file from scratch.
   * Inspect your `.tf` configuration files and run `terraform import <resource_type>.<resource_name> <resource_ocid>` for each existing OCI resource until all infrastructure is mapped back into a fresh `terraform.tfstate` file.



## 3. What happens when multiple developers execute `terraform apply` simultaneously on the same OCI infrastructure using a shared remote state file in OCI Object Storage? How does Terraform handle concurrent operations, how does state locking prevent conflicts or state corruption, and what should you do if a state lock becomes stuck?

### What Happens During Concurrent `terraform apply` Executions

When two developers run `terraform apply` at the exact same time against the same shared remote state file in OCI Object Storage, Terraform enforces **state locking** (when supported by the backend, such as the native `oci` backend introduced in Terraform 1.12+) to serialize access:

1. **First Developer Succeeds:** Developer A initiates `terraform apply`. Terraform acquires a lock on the remote state file in OCI Object Storage, reads the current state, provisions or updates the OCI infrastructure, writes the updated state back to the bucket, and releases the lock.
2. **Second Developer is Blocked:** Developer B initiates `terraform apply` a few seconds later while Developer A's run is still active. Terraform detects the existing lock and immediately aborts Developer B's execution with an `Error acquiring the state lock` message displaying the **Lock ID**, who holds the lock, and when it was created.

> **Note:** If you use a legacy backend configuration that does **not** support locking (such as a basic `http` backend using an OCI Pre-Authenticated Request URL without locking middleware), both runs execute simultaneously. This causes a **race condition** where the last write overwrites the earlier state updates, resulting in orphaned OCI resources, duplicate creation errors, or a corrupted `terraform.tfstate` file.


### How Terraform Handles Concurrent Operations and Prevents Corruption

Terraform prevents conflicts and state corruption through an atomic **first-writer-wins** locking mechanism:

* **Conditional Lock Object Creation:** Using the native `oci` backend, Terraform leverages OCI Object Storage's optimistic concurrency control via the `If-None-Match: *` HTTP header. Before reading or modifying state, Terraform attempts to create a temporary `.lock` object (for example, `terraform.tfstate.lock`) in the same Object Storage bucket.
* **Atomic Rejection of Competing Runs:** OCI Object Storage only creates the lock file if it does not already exist. If a lock object is already present, OCI rejects the second developer's request with an `HTTP 412 Precondition Failed` response, forcing Terraform to halt safely before touching the state file or OCI APIs.
* **Automatic Lock Release:** Once the active `terraform apply` finishes writing the new state to OCI Object Storage, Terraform deletes the `.lock` object so subsequent team members or CI/CD pipelines can proceed cleanly.
* **Optional Queueing with `-lock-timeout`:** Instead of failing immediately when brief overlaps occur in CI/CD pipelines, developers or automation scripts can pass a timeout flag so Terraform waits for the lock to clear:
  ```bash
  terraform apply -lock-timeout=5m
  ```

### How to Resolve a Stuck State Lock

A state lock can become stuck if a developer's laptop loses network connectivity, a terminal crashes, or a CI/CD runner terminates unexpectedly mid-apply before deleting the `.lock` object. To safely clear a stuck lock:

1. **Verify No Active Run is in Progress:**
   * Check with your team and inspect your CI/CD pipeline logs to confirm that no `terraform apply` or `terraform destroy` process is still running. Force-unlocking while another run is active will corrupt your state file.

2. **Retrieve the Lock ID and Run `terraform force-unlock`:**
   * Copy the `ID` value printed in the `Error acquiring the state lock` output.
   * Run the force-unlock command with that specific Lock ID:
     ```bash
     terraform force-unlock <LOCK_ID>
     ```
   * Type `yes` when prompted (or pass `-force` in automation) to instruct Terraform to remove the stale `.lock` object from OCI Object Storage.

3. **Manually Delete the Lock Object (Fallback):**
   * If `terraform force-unlock` fails due to network or credential issues, open the OCI Console (or use the OCI CLI), locate the `.lock` object inside your state bucket, and delete it manually:
     ```bash
     oci os object delete --bucket-name <tf-state-bucket> --object-name <path/to/terraform.tfstate.lock>
     ```

4. **Verify State Integrity:**
   * After removing the stuck lock, run `terraform plan` (or `terraform plan -refresh-only`) to confirm that the lock clears properly and check whether the interrupted run left any partially provisioned resources in OCI.




## 4. What is Terraform Import in Oracle Cloud Infrastructure (OCI), why is it required when existing OCI resources are created manually outside Terraform, and how can you import those resources into Terraform state and bring them under Terraform management without recreating them?

### What is Terraform Import in OCI?

**Terraform Import** is a mechanism that brings existing, real-world OCI resources—which were created manually in the OCI Console, via the OCI CLI, or through another automation tool—under Terraform management. It maps the live OCI resource's unique identifier (its **OCID**) to a corresponding resource block in your `.tf` configuration and records its current attributes inside the `terraform.tfstate` file.


### Why Terraform Import is Required

Terraform only manages resources that are tracked in its `terraform.tfstate` file:

* **Terraform Ignores Unmapped Resources:** If an administrator creates a Virtual Cloud Network (VCN) or Compute instance manually in the OCI Console, Terraform has no record of its OCID in the state file. Even commands like `terraform plan -refresh-only` ignore it.
* **Prevents Duplicate Creation or Errors:** If you simply write a `resource "oci_core_vcn"` block in your `.tf` files for an existing VCN and run `terraform apply` without importing it first, Terraform assumes the VCN does not exist and attempts to create a brand-new duplicate VCN (or fails due to naming/CIDR conflicts).
* **Avoids Service Disruption:** Terraform Import bridges the gap between live OCI infrastructure and your `.tf` code, allowing you to manage, update, or scale existing production resources without destroying and recreating them.


### How to Import Existing OCI Resources Without Recreating Them

You can import existing OCI resources using either the modern **Declarative `import` Block** (Terraform 1.5+, which can also auto-generate your `.tf` code) or the traditional **CLI `terraform import` Command**.

#### Method 1: Using the Declarative `import` Block (Recommended)

This workflow lets you preview the import during `terraform plan` and automatically generate the matching HCL configuration file.

1. **Locate the Resource OCID:**
   * Copy the **OCID** of the existing resource from the OCI Console or OCI CLI (for example, `ocid1.vcn.oc1.iad.aaaaaaaaxxxxx`).

2. **Add an `import` Block in Your `.tf` File:**
   * Create a file (such as `imports.tf`) specifying the target Terraform address and the OCI resource OCID.

   * **Option A: Importing Directly into a Root Resource**
     ```hcl
     import {
       to = oci_core_vcn.imported_vcn
       id = "ocid1.vcn.oc1.iad.aaaaaaaaxxxxx"
     }
     ```

   * **Option B: Importing into a Module (e.g., with `for_each`)**
     ```hcl
     import {
       to = module.vcn["prod_vcn"].oci_core_vcn.this
       id = "ocid1.vcn.oc1.iad.aaaaaaaaxxxxx"
     }
     ```
     *(Note: Replace `oci_core_vcn.this` with the exact resource name defined inside your module.)*

3. **Auto-Generate the HCL Resource Configuration:**
   * Run `terraform plan` with the `-generate-config-out` flag so Terraform inspects the live OCI resource and writes its configuration automatically:
     ```bash
     terraform plan -generate-config-out=generated_vcn.tf
     ```

4. **Review and Clean Up the Generated `.tf` File:**
   * Open `generated_vcn.tf`, copy the resource block, and paste it into your main Terraform configuration file so the configuration stays clean and maintainable.
   * Delete `generated_vcn.tf` afterward so you don't end up with duplicate resource definitions or leftover temporary files.

5. **Apply the Import to Update State:**
   * Run `terraform apply` to record the resource in `terraform.tfstate`:
     ```bash
     terraform apply
     ```
   * Terraform outputs `Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.`, confirming the live OCI resource was adopted without recreation. Once applied, you can safely delete the `import` block.




## 5. Suppose you want to change the name (`display_name`) of an existing OCI resource managed by Terraform. How can you determine whether Terraform will update the resource in place or destroy and recreate it? How can you safely change the resource name without recreating the existing OCI resource?

### How to Determine In-Place Update vs. Destroy and Recreate

1. **Run `terraform plan` and Check the Action Symbol:**
   * Update the configuration in your `.tf` file and run `terraform plan`.
   * **`~` (Update in-place):** Confirms Terraform will modify the existing OCI resource without recreating it (`Plan: 0 to add, 1 to change, 0 to destroy`).
   * **`-/+` (Destroy and create replacement):** Indicates Terraform plans to destroy the existing resource and create a new one (`# forces replacement`).

2. **Check the OCI Terraform Provider Documentation:**
   * In the OCI provider documentation, attributes marked **`(Updatable)`**—such as `display_name` on Compute instances, VCNs, and Subnets—are updated in place.


### How to Safely Change the Resource Name Without Recreating It

When changing both the OCI `display_name` and the Terraform resource/module identifier (such as a `for_each` map key), use a `moved` block so Terraform updates the state address instead of recreating the resource:

1. **Update the Name in Your Main Configuration File:**
   * Change the key/name (e.g., from `"flipkart_vm"` to `"flipkart_vm1"`) and update `display_name` in your `.tf` configuration.

2. **Create a `moved.tf` File with a `moved` Block:**
   ```hcl
   moved {
     from = module.instance["flipkart_vm"]
     to   = module.instance["flipkart_vm1"]
   }
   ```

3. **Verify the Plan:**
   ```bash
   terraform plan
   ```
   * Confirm the output shows **`# module.instance["flipkart_vm"] has moved to module.instance["flipkart_vm1"]`**, **`~ update in-place`**, and **`0 to destroy`**.

4. **Apply and Clean Up:**
   ```bash
   terraform apply
   ```
   * Terraform updates the state mapping and renames the existing OCI resource in place with zero downtime. Once applied across all environments, you can delete `moved.tf`.





## 6. Suppose `terraform apply` is running against OCI infrastructure, but the process fails, the terminal crashes, or the connection to OCI is lost midway through execution. What happens to the resources that Terraform was creating or modifying, how does Terraform state handle partially completed operations, and how can you safely recover and continue the deployment without creating duplicate resources or corrupting the Terraform state?

### What Happens to OCI Resources When `terraform apply` Fails Midway

Terraform does **not** perform automatic rollbacks when an apply operation fails or crashes midway:

* **Completed Resources Remain Active:** Any OCI resources that finished provisioning or updating before the crash (such as a VCN or Subnet) remain live and untouched in OCI.
* **In-Flight Resources May Finish or Fail:** If an API request to create a slow-provisioning resource (like an OCI Compute Instance or Autonomous Database) was already accepted by OCI before your terminal lost connection, OCI continues provisioning that resource on the server side in the background.
* **Unstarted Dependent Resources Are Skipped:** Any downstream resources that depended on the failed or interrupted resource are not created.


### How Terraform State Handles Partially Completed Operations

Terraform updates its state file incrementally as each individual resource operation finishes, rather than waiting until the entire `terraform apply` finishes:

1. **Clean API Error (Graceful Failure):**
   * If OCI returns an error (such as a service limit exceeded or invalid CIDR block), Terraform records all resources that succeeded up to that point into the remote `terraform.tfstate` file, marks any partially failed resource as **tainted** (if applicable), and cleanly releases the state lock.
2. **Hard Crash or Lost Connection (Abrupt Termination):**
   * **State Lock Left Behind:** Because the process died before completing cleanup, the remote `.lock` object often remains stuck in OCI Object Storage.
   * **State Lag Behind OCI:** If an OCI API call succeeded right as the network dropped, the resource may exist in OCI even though Terraform crashed before writing its OCID to `terraform.tfstate`. (If Terraform fails to write to a remote backend due to a network drop, it saves an emergency `errored.tfstate` file locally in your working directory so no state data is lost.)


### How to Safely Recover and Continue the Deployment

Follow these steps to recover safely without corrupting state or creating duplicate OCI resources:

1. **Check for a Local `errored.tfstate` File:**
   * Inspect your working directory for an `errored.tfstate` file. If present, Terraform saved the latest state locally when the remote upload failed. Push it to your OCI Object Storage backend after verifying no other runs are active:
     ```bash
     terraform state push errored.tfstate
     ```

2. **Clear Any Stuck State Lock:**
   * If running `terraform plan` reports `Error acquiring the state lock`, confirm no other deployment is active and unlock the state using the Lock ID shown in the error message:
     ```bash
     terraform force-unlock <LOCK_ID>
     ```

3. **Reconcile In-Flight OCI Resources (Preventing Duplicates):**
   * Check the OCI Console for any resource that was mid-creation when the crash occurred.
   * **If the resource finished creating in OCI and is already in `terraform.tfstate`:** You do not need to do anything; Terraform already tracks it.
   * **If the resource finished creating in OCI but is missing from `terraform.tfstate`:** Import its OCID into your state file before running apply again so Terraform adopts it instead of creating a duplicate:
     ```bash
     terraform import <resource_type>.<resource_name> <resource_ocid>
     ```
   * **If the resource is stuck in a `FAILED` or incomplete state in OCI:** Delete the broken resource in the OCI Console (or taint it using `terraform apply -replace="<resource_type>.<resource_name>"`) so Terraform rebuilds it cleanly.

4. **Refresh State and Resume Deployment:**
   * Run `terraform plan` to let Terraform refresh the status of all tracked resources in OCI and calculate only the remaining changes needed to reach your desired configuration:
     ```bash
     terraform plan
     ```
   * Once the plan looks accurate and shows no unexpected duplicate creations, resume the deployment:
     ```bash
     terraform apply
     ```




## 7. Suppose you want to destroy and recreate only a specific OCI resource managed by Terraform without affecting or recreating any other existing resources. How can you achieve this using Terraform, which commands or options should you use, and how can you verify that only the targeted resource will be destroyed and recreated?

### How to Destroy and Recreate a Specific OCI Resource

To force Terraform to destroy and recreate a single unhealthy, corrupted, or misconfigured OCI resource (such as a Compute instance or Bastion session) without modifying your `.tf` code or affecting unrelated infrastructure, use the **`-replace`** flag with `terraform plan` and `terraform apply` (introduced in Terraform v0.15.2+ as the modern replacement for the deprecated `terraform taint` command).

### Commands and Options to Use

1. **Identify the Exact Terraform Resource Address:**
   * List the resources tracked in your current Terraform state to copy the exact resource address:
     ```bash
     terraform state list
     ```
   * Example output:
     ```text
     oci_core_vcn.prod_vcn
     oci_core_subnet.public_subnet
     oci_core_instance.web_server
     ```

2. **Preview the Replacement Plan Using `-replace`:**
   * Run `terraform plan` with the `-replace="<RESOURCE_ADDRESS>"` option to instruct Terraform to schedule only that specific resource for destruction and recreation:
     ```bash
     terraform plan -replace="oci_core_instance.web_server"
     ```
   * *(Note: If your resource uses `count` or `for_each`, wrap the address in single quotes in bash/zsh to avoid shell expansion issues, such as `-replace='oci_core_instance.web_server[0]'` or `-replace='oci_core_instance.web_server["app1"]'`.)*

3. **Execute the Targeted Replacement:**
   * Once verified, apply the replacement using the exact same `-replace` flag:
     ```bash
     terraform apply -replace="oci_core_instance.web_server"
     ```

> **Why Use `-replace` Instead of `terraform taint`?**
> `terraform taint` modifies the shared `terraform.tfstate` file immediately, which can confuse team members or cause an automated CI/CD pipeline to unexpectedly destroy the resource on its next run. Passing `-replace` directly to `terraform plan` and `terraform apply` keeps the replacement explicit, atomic, and reviewable within a single execution workflow.


### How to Verify Only the Targeted Resource is Affected

Before confirming `yes` during `terraform apply`, carefully inspect the execution plan output:

1. **Check the Resource Action Symbols (`-/+`):**
   * Verify that only your targeted resource displays **`-/+ destroy and then create replacement`** accompanied by the reason `# forces replacement (requested by user)`.
   * Confirm that unrelated resources (such as your VCN, Subnets, and Security Lists) do not appear in the change list at all.

2. **Verify the Plan Summary Line:**
   * Inspect the summary footer at the bottom of the plan output:
     ```text
     Plan: 1 to add, 0 to change, 1 to destroy.
     ```
   * Confirm the counts show **`1 to add`** and **`1 to destroy`** (unless a downstream resource explicitly depends on a computed attribute of the recreated resource—such as a `oci_core_volume_attachment` tied to a recreated Compute instance's OCID, in which case Terraform will also list that dependent attachment in the plan so you can see the full impact beforehand).




## 8. How do you securely manage and protect sensitive information such as OCI credentials, API keys, passwords, database credentials, and other secrets in Terraform? What are the best practices for preventing secrets from being exposed in `.tf` files, `.tfvars` files, Terraform state files, logs, and version control systems?

### How to Securely Manage Secrets in Terraform for OCI

Terraform requires sensitive values—such as OCI API signing keys, Autonomous Database admin passwords, and application secrets—during execution, yet it stores resource attributes in plain text inside `terraform.tfstate`. Protecting these secrets requires a layered defense across authentication, code, state storage, and CI/CD pipelines.


### Best Practices Across Each Layer

#### 1. Securing OCI Authentication (Eliminating Hardcoded Credentials)
* **Use Instance Principals or Resource Principals (Recommended for OCI Runners):** When running Terraform from an OCI Compute instance, OCI DevOps Build Pipeline, or OCI Functions, authenticate via **Instance Principals** or **Resource Principals** (`auth = "InstancePrincipal"` or `auth = "ResourcePrincipal"`). This eliminates static API keys, private `.pem` files, and tenancy OCIDs entirely.
* **Use Workload Identity Federation (OIDC) for External CI/CD:** When running Terraform from GitHub Actions, GitLab CI, or Jenkins, configure OCI IAM Workload Identity Federation to exchange short-lived OIDC tokens instead of storing long-lived OCI API private keys.
* **Use Environment Variables for Local Development:** Pass OCI credentials via standard environment variables (`TF_VAR_db_admin_password`, `OCI_CLI_KEY_FILE`, or `~/.oci/config` profiles) rather than writing them inside `.tf` files.

#### 2. Protecting `.tf` Files, `.tfvars` Files, and Version Control (Git)
* **Never Hardcode Secrets in `.tf` Files:** Define input variables without default secret values, and mark them with **`sensitive = true`**:
  ```hcl
  variable "db_admin_password" {
    description = "Admin password for OCI Autonomous Database"
    type        = string
    sensitive   = true
  }
  ```
* **Exclude Secret `.tfvars` Files via `.gitignore`:** Never commit `terraform.tfvars`, `*.auto.tfvars`, or private `.pem` key files to Git. Add them to `.gitignore` and provide a sanitized `terraform.tfvars.example` file with placeholder values for documentation.
* **Enable Pre-Commit Secret Scanning:** Install tools like `gitleaks`, `trufflehog`, or `git-secrets` as pre-commit hooks and CI checks to block accidental commits containing private keys, passwords, or OCIDs.

#### 3. Fetching Secrets Dynamically from OCI Vault
* **Retrieve Secrets at Runtime:** Store database passwords, API tokens, and SSH keys inside **OCI Vault** (backed by HSM) and fetch them dynamically during `terraform apply` using the `oci_secrets_secretbundle` data source rather than passing them through `.tfvars` files:
  ```hcl
  data "oci_secrets_secretbundle" "db_password" {
    secret_id = var.db_password_secret_ocid
  }

  resource "oci_database_autonomous_database" "prod_db" {
    # ... other required arguments ...
    admin_password = base64decode(data.oci_secrets_secretbundle.db_password.secret_bundle_content[0].content)
  }
  ```
* **Use Ephemeral Values (Terraform 1.10+):** Where supported by the provider, use `ephemeral` blocks and write-only arguments so secret values are used during the API call without ever being persisted to the Terraform state file.

#### 4. Securing Terraform State Files in OCI Object Storage
* **Store State Remotely—Never Locally or in Git:** Always store `terraform.tfstate` in a private **OCI Object Storage** bucket, and ensure `*.tfstate` and `*.tfstate.backup` are listed in `.gitignore`.
* **Encrypt State with Customer-Managed Keys (CMK):** Configure the OCI Object Storage state bucket to use **OCI Vault** master encryption keys so state files are encrypted at rest with keys you control and audit.
* **Enforce Strict IAM Access and Versioning:** Restrict bucket read/write permissions strictly to the Terraform automation principal and break-glass admins, enable **Object Versioning**, and enforce **Private Access** via an OCI Service Gateway.

#### 5. Preventing Secret Exposure in CLI Output and CI/CD Logs
* **Mark Outputs as Sensitive:** Any output derived from a secret or sensitive attribute must include `sensitive = true` so Terraform redacts it (`(sensitive value)`) in terminal and CI/CD logs:
  ```hcl
  output "db_connection_password" {
    value     = var.db_admin_password
    sensitive = true
  }
  ```
* **Avoid `TF_LOG=TRACE` or `DEBUG` in Shared CI/CD Pipelines:** Verbose debug logs print raw HTTP request and response payloads, which can expose base64-decoded secret bundles or headers. Only enable debug logging locally in secure environments and scrub logs immediately afterward.




## 9. Can you walk me through your Standard Terraform Workflow & which Commands do you use at Each Stage


### Stage 1: Write & Configure Code (Configuration-Driven Setup)
* **What I Do:**
  * Keep core infrastructure logic modular inside reusable `.tf` files (`main.tf`, `variables.tf`, `outputs.tf`, `providers.tf`) and supply environment-specific values (CIDR blocks, compartment OCIDs, shapes, instance counts) strictly inside `.tfvars` files (`dev.tfvars`, `prod.tfvars`).
  * Ensure sensitive files (`*.tfvars`, `.terraform/`, `*.tfstate`) are listed in `.gitignore`.

### Stage 2: Initialize the Working Directory (`terraform init`)
* **Command Used:**
  ```bash
  terraform init
  ```
  *(Or `terraform init -upgrade` when updating provider/module versions)*
* **What Happens:**
  * Downloads the required **OCI Provider plugin** (`hashicorp/oci`), initializes all local/remote **modules**, and connects to the **Remote State Backend** (such as an OCI Object Storage S3-compatible bucket with state locking).

### Stage 3: Format & Validate Syntax (`terraform fmt` & `terraform validate`)
* **Commands Used:**
  ```bash
  terraform fmt -recursive
  terraform validate
  ```
* **What Happens:**
  * `terraform fmt -recursive` formats all `.tf` and `.tfvars` files to canonical HCL style across root and child modules.
  * `terraform validate` checks syntax, variable types, and internal resource references locally before making any API calls to OCI.

### Stage 4: Preview & Review Execution Plan (`terraform plan`)
* **Command Used:**
  ```bash
  terraform plan -var-file="dev.tfvars" -out="tfplan.out"
  ```
* **What Happens:**
  * Refreshes current OCI resource state, compares desired `.tf` configuration against existing infrastructure, and outputs a color-coded execution plan:
    * **`+` (Create):** New resources to be provisioned.
    * **`~` (Update in-place):** Non-destructive updates (e.g., adding a Security List rule or tag).
    * **`-/+` (Destroy & Recreate):** Destructive replacement (checked carefully so running VMs or volumes aren't wiped accidentally!).
  * Saving `-out="tfplan.out"` guarantees the exact reviewed plan is what gets executed next.

### Stage 5: Provision / Apply Changes (`terraform apply`)
* **Command Used:**
  ```bash
  terraform apply "tfplan.out"
  ```
  *(Or `terraform apply -var-file="dev.tfvars"` with interactive `yes` approval)*
* **What Happens:**
  * Acquires a state lock, calls the OCI APIs in dependency order (e.g., VCN -> Subnet -> Compute -> Block Volume Attachment), provisions the resources, and updates `terraform.tfstate` along with `terraform output` values (like Private/Public IPs and OCIDs).

### Stage 6: Verify & Clean Up (`terraform destroy`)
* **Commands Used:**
  ```bash
  terraform output
  terraform state list
  terraform destroy -var-file="dev.tfvars"   # Used only when tearing down test/lab environments
  ```
* **What Happens:**
  * `terraform output` and `terraform state list` confirm all expected resources are tracked cleanly in state (paired with verification in the OCI Console).
  * `terraform destroy -var-file="dev.tfvars"` cleanly tears down temporary dev/lab environments in reverse dependency order to prevent idle cloud costs.











