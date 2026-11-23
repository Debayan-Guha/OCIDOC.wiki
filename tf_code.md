

## 1. Initialization & Providers

| Command | Clear Explanation (What & Why) |
| :--- | :--- |
| `terraform init` | Prepares a new or existing Terraform working directory. It downloads provider plugins, installs modules, and configures the state backend. |
| `terraform init -upgrade` | Updates all previously downloaded provider plugins and modules to the newest versions allowed by your version constraints. |
| `terraform init -reconfigure` | Forces Terraform to ignore any saved backend settings and configure the backend cleanly from your current `.tf` code (without migrating old state). |
| `terraform init -migrate-state` | Reconfigures the backend and automatically copies your existing state file from the old backend (e.g., local) to the new backend (e.g., S3). |
| `terraform init -backend=false` | Skips backend initialization. Useful when running `terraform validate` in CI/CD pipelines without cloud credentials. |
| `terraform get` | Downloads and installs modules referenced in your configuration without initializing providers or backends. |
| `terraform get -update` | Checks for and downloads newer versions of already-installed modules. |
| `terraform providers` | Displays a tree of all providers required by your configuration and installed modules. |
| `terraform providers lock` | Generates or updates the `.terraform.lock.hcl` file to pin exact provider hashes across multiple operating systems (e.g., `-platform=linux_amd64`). |
| `terraform providers mirror <dir>` | Downloads all required provider plugins into a local directory so you can run Terraform in air-gapped/offline environments. |
| `terraform providers schema -json` | Outputs the full JSON schema (all supported attributes and blocks) for every provider used in the configuration. |

---

## 2. Validation & Formatting

| Command | Clear Explanation (What & Why) |
| :--- | :--- |
| `terraform fmt` | Automatically rewrites `.tf` files in the current directory to match Terraform's standard style and indentation rules. |
| `terraform fmt -recursive` | Formats `.tf` files in the current directory **and** inside all nested subdirectories (such as `modules/`). |
| `terraform fmt -check` | Checks whether files are properly formatted without modifying them. Exits with a non-zero code if changes are needed (used in CI/CD). |
| `terraform fmt -diff` | Displays a line-by-line diff of the formatting changes `terraform fmt` would make. |
| `terraform validate` | Checks whether your configuration is syntactically valid and internally consistent (e.g., valid variable types and resource attributes) without connecting to cloud APIs. |
| `terraform validate -json` | Outputs validation errors and warnings in machine-readable JSON format for CI/CD tools. |

---

## 3. Planning, Execution & Replacement

| Command | Clear Explanation (What & Why) |
| :--- | :--- |
| `terraform plan` | Compares your `.tf` code against real-world infrastructure and state, showing what will be created (`+`), updated (`~`), or destroyed (`-`). Makes no real changes. |
| `terraform plan -out=tfplan` | Saves the exact execution plan to a binary file (`tfplan`). Passing this file to `apply` guarantees Terraform executes only what you reviewed. |
| `terraform plan -var="key=value"` | Sets or overrides a single input variable directly from the command line. |
| `terraform plan -var-file="prod.tfvars"` | Loads variable values from a specific `.tfvars` file (useful for separate environments like dev, staging, and prod). |
| `terraform plan -refresh-only` | Checks if real-world infrastructure has drifted from your state file without proposing any changes to your resources. |
| `terraform plan -refresh=false` | Skips querying cloud APIs to refresh resource status before planning. Makes planning much faster on large infrastructures. |
| `terraform plan -detailed-exitcode` | Returns custom exit codes for automation scripts: `0` = no changes, `1` = error, `2` = changes are pending. |
| `terraform plan -destroy` | Previews everything that would be deleted if you ran `terraform destroy`, without actually deleting anything. |
| `terraform plan -replace="<address>"` | Previews forcing a specific resource (e.g., `aws_instance.web`) to be destroyed and recreated, even if its configuration did not change. |
| `terraform apply` | Executes the actions proposed in a Terraform plan after asking you to type `yes` to confirm. |
| `terraform apply "tfplan"` | Applies a previously saved plan file immediately without asking for confirmation. |
| `terraform apply -auto-approve` | Skips the interactive `yes` confirmation prompt and applies changes immediately. |
| `terraform apply -replace="<address>"` | Forces Terraform to destroy and recreate a specific broken or tainted resource during apply (replaces the deprecated `terraform taint` command). |
| `terraform apply -target="<address>"` | Restricts Terraform to apply changes **only** to the specified resource and its dependencies. Use sparingly for emergency fixes. |
| `terraform apply -parallelism=<n>` | Controls how many concurrent operations Terraform runs at once (default is `10`). Lower this if you hit cloud API rate limits. |
| `terraform destroy` | Deletes all real-world infrastructure currently tracked in your Terraform state after interactive confirmation. |
| `terraform destroy -auto-approve` | Destroys all managed infrastructure immediately without asking for `yes` confirmation. |
| `terraform destroy -target="<address>"` | Destroys **only** the specified resource (and anything that depends on it) while leaving the rest of your infrastructure intact. |

---

## 4. Importing & Config Generation

| Command | Clear Explanation (What & Why) |
| :--- | :--- |
| `terraform plan -generate-config-out=<file.tf>` | Reads `import {}` blocks in your code and automatically writes matching HCL `resource` blocks into `<file.tf>` so you don't have to write them manually. |
| `terraform import <address> <id>` | Brings an existing cloud resource (`<id>`) under Terraform's management at `<address>` in your state file. Requires you to write the matching `.tf` resource block first. |

---

## 5. State Management

| Command | Clear Explanation (What & Why) |
| :--- | :--- |
| `terraform state list` | Lists the resource addresses of every object currently tracked inside your Terraform state file. |
| `terraform state show <address>` | Prints all stored attributes and metadata for a single resource in your state file. |
| `terraform state mv <source> <dest>` | Renames a resource or moves it into/out of a module inside the state file so Terraform does not destroy and recreate the real resource. |
| `terraform state rm <address>` | Removes a resource from Terraform's state tracking without deleting the actual resource in your cloud account. |
| `terraform state pull` | Downloads the current state (local or remote) and prints the raw JSON to your terminal. |
| `terraform state push <file.tfstate>` | Manually uploads a local state file to overwrite the remote state. Dangerous—use only for disaster recovery. |
| `terraform state replace-provider <old> <new>` | Updates the provider source address inside the state file (for example, migrating from a community fork to an official HashiCorp provider). |
| `terraform force-unlock <LOCK_ID>` | Manually removes a state lock if a previous Terraform process crashed and left the state locked. |
| `terraform apply -refresh-only` | Updates your state file to match changes made manually outside Terraform (replaces the older `terraform refresh` command safely with confirmation). |
| `terraform refresh` | *(Legacy)* Updates the state file to match real-world infrastructure immediately without a confirmation prompt. Prefer `terraform apply -refresh-only`. |

---

## 6. Workspaces (Multiple Environments in One Backend)

| Command | Clear Explanation (What & Why) |
| :--- | :--- |
| `terraform workspace list` | Lists all available workspaces and marks the currently active one with an asterisk (`*`). |
| `terraform workspace new <name>` | Creates a brand-new isolated state workspace (e.g., `dev` or `staging`) and switches to it immediately. |
| `terraform workspace select <name>` | Switches your active working context to an existing workspace. |
| `terraform workspace show` | Prints only the name of the currently active workspace (useful in shell scripts). |
| `terraform workspace delete <name>` | Deletes an unused workspace (the workspace must be empty unless you pass `-force`). |

---

## 7. Inspection, Testing & Debugging

| Command | Clear Explanation (What & Why) |
| :--- | :--- |
| `terraform output` | Displays all `output` block values defined in your root module. |
| `terraform output -raw <name>` | Prints the exact string value of a single output without quotes—ideal for passing values into shell variables. |
| `terraform output -json` | Prints all output values formatted as JSON for downstream scripts or tools. |
| `terraform show` | Displays a human-readable summary of either the current state file or a saved plan file (`terraform show tfplan`). |
| `terraform show -json` | Outputs the full state or saved plan file in structured JSON format for policy engines (like OPA/Sentinel). |
| `terraform test` | Runs automated integration/unit tests defined in `.tftest.hcl` files to verify your infrastructure behaves as expected. |
| `terraform console` | Opens an interactive prompt where you can test Terraform functions, expressions, and variable lookups against your current state. |
| `terraform graph` | Outputs a visual dependency graph of your resources in DOT format (pipe to `dot -Tpng > graph.png` using Graphviz to render an image). |
| `terraform version` | Prints the installed Terraform CLI version and the versions of all active provider plugins. |
