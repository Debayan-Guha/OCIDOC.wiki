# Create Api Token for user

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/900916ff-ea6a-4d7c-a55b-dfae4cdc3538" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1df15c04-101d-40da-9c56-e5fb2e2b9436" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/941a2f2d-b04c-42fc-b8c7-9403419cb0e2" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/321535b8-591b-4960-8a3e-9948b1b80aba" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/839ef7d7-4bd0-464d-80ba-7807609f6aac" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/576c6bd4-3197-49f9-9cab-8fd4c720c5a9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e446e449-a466-463c-879d-a87b789d1424" />

---

# Creating Terraform  script for instance

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bcf6efa6-135e-446e-9897-828268012568" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a33104d0-bf44-4e19-9993-997e15453447" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/be254dbf-2442-40a5-b836-dbedb4dfa62f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7a1160ab-e536-438a-a1e7-bf30cdb32212" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b424dda0-428f-4a4c-93e1-00663207e6cb" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e85c06d2-6bf9-40fb-b64c-af1dfdb6bced" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7bd5f86f-31c8-4e02-b0f8-b281c6c31301" />



---


# Run instance using terraform script from OCI cli

* **step 1:** Open the vscode from cli and copy paste the downloaded script and the private key.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c02ce10f-b4ae-49d1-b5f7-82cc904ed46a" />
<img width="738" height="702" alt="image" src="https://github.com/user-attachments/assets/2917d189-abc9-4454-9501-d8374f88f1cc" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5d53eb64-da1b-473f-b4ab-612e951aa541" />


* **step 2:** Modify the terraform script by adding the api key credentials to the provider section.

```
provider "oci" {

  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
  user_ocid        = "ocid1.user.oc1..aaaaaaaacb7wiea2dkt6ao5lxpqyniwlxvuckblhfy5eela7lzhdmqlukkha"
  fingerprint      = "57:5a:6e:54:79:10:42:bf:56:3b:36:18:c3:9c:d8:71"
  private_key_path = "/home/debayanguh/hub_vm_terraform_pk.pem"
  region           = "eu-frankfurt-1"
  
}
```

<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/a823cf7d-1a7f-40bf-b123-81d50ed2d859" />


* **step 3:** Change the private key permission.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/53a4fa2a-1189-4261-bcf2-e398b2b01dda" />


* **step 4:** Modify the public ip to `true`.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d1c89be2-3f70-4c2b-aaed-4d4862ef637e" />



* **step 5:** Initialize the terraform working directory.

```bash
# initializes a working directory containing Terraform configuration files. 
#It prepares the directory so Terraform can run other commands like plan and apply.

terraform init
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/698c0211-32dd-4b71-99d4-ac3532e48c70" />


* **step 6:** Generate execution plan. Preview infrastructure changes before applying.


```bash
# creates an execution plan, letting you preview the changes Terraform plans to make to your infrastructure. 
# It acts as a safety check before you modify real cloud resources.

terraform plan
```
<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/aec0adba-574a-4dfe-b96c-b9c377690a70" />



* **step 7:** If the plan is hanging then enable the terraform log for debug.

```text
If terraform plan hangs or authentication fails, enable Terraform debug
logging and inspect the output.

If the provider block already contains:

auth = "APIKey"

then Terraform should use API Key Authentication directly and the OCI_AUTH
environment variables normally do not need to be unset.

Only check and unset OCI_AUTH variables if Terraform is still attempting
to use Instance Principal Authentication unexpectedly.
```

<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/1b0c2494-f11a-4af0-9730-a916b6f5b79b" />


<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/57645c94-dc1a-428d-97b0-d7cab34671d8" />

**It is saying that " Ignoring all user credentials for instanceprincipal authentication "**
- **Meaning:**
   - Terraform detected Instance Principal authentication and therefore ignored the API Key credentials (user_ocid, fingerprint, private_key_path).

   - **Reason:**
     - Only one OCI authentication method can be active at a time.
     - If Instance Principal is selected through environment variables, Terraform ignores user-based API key authentication and uses the identity of the OCI instance/Cloud Shell instead.


```text
Read Provider Block
        ↓
Detected Instance Principal
        ↓
Ignored user_ocid
Ignored fingerprint
Ignored private_key_path
        ↓
Tried Instance Principal Authentication
```


**We need to check the environment variables setting**

```bash
# Check if Cloud Shell injected OCI variables
set | grep OCI
```

<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/18c35c4c-c9f8-4c5b-877e-87522b46bc9b" />

 
**Now unset the OCI Instance Principal environment variables.**
```text
unset only affects the current shell session.

When the terminal is closed, all shell variables are lost.
When a new OCI Cloud Shell terminal starts, OCI environment variables
such as OCI_AUTH=InstancePrincipal may be automatically recreated by
Cloud Shell startup scripts.

Therefore, unset may need to be executed again in each new terminal
session unless the root cause is removed or Terraform is explicitly
configured to use API Key authentication. 
```
```bash
unset OCI_AUTH
unset OCI_AUTH_TYPE
unset OCI_CLI_USE_INSTANCE_METADATA_SERVICE

# Verify they are removed
env | grep OCI
```
<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/b1512005-c188-4e34-ba64-2f2b39c2c94f" />


**Now disable the terraform log and run the plan**
<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/c9988bd9-2cc0-411e-8fdc-ff2a6579f919" />
<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/7ca5d33d-73fd-48bc-b213-4c1cc3c3cf9c" />

* **step 8:** Now run or apply the terraform script.
```bash
# Apply all resources defined in the current Terraform configuration directory
terraform apply
```
```text
You cannot apply a specific .tf file.

Terraform always loads all .tf files in the current directory.

To apply only one instance, use:
terraform apply -target=<resource_address>

or place that instance in a separate directory/module.

terraform/
├── vm1/
│   └── main.tf
├── vm2/
│   └── main.tf
├── vm3/
│   └── main.tf
```
<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/b7311673-13e6-432b-9eae-b081a7c1a41f" />
<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/a2ba1dbd-969a-473f-805e-1319d3115f0c" />



* **step 9:** Destroy or termination the instance.
```bash
terraform destroy
```

<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/47740db4-1b48-49c7-a832-bd9ad65df5cc" />
<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/94aa8005-9681-49bb-8061-6b93e5697fad" />
<img width="1360" height="577" alt="image" src="https://github.com/user-attachments/assets/f1dc5630-91fa-4339-8df1-4434c19f60ad" />


---

# Run instance using terraform script from OCI console

* **step 1:** Goes to console .
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a1c89c46-2e4e-4c86-97ab-3b7a03d1a72c" />


* **step 2:** Modify the script if contain the provider. No auth, tenancy_ocid, user_ocid, fingerprint, or private_key_path is required because OCI Resource Manager handles authentication automatically.

```bash
provider "oci" {
  region = "eu-frankfurt-1"
}
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bf3d4ea2-0bda-4b8c-86bb-13b30f831fab" />

* **step 3:** Create the stack.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/44deb995-cf12-403b-a5f4-22268d9579aa" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2c1242df-840f-425b-87c2-e5d612144b1b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dc59e148-0f70-470e-8c28-f29467a0ed1b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/605d8a6e-d3aa-494f-b40f-a830fe9024dd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/edcd730e-8a3f-4f40-88aa-74f8c59b070d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c939ee41-5019-4cbc-a354-ae32bf7d2073" />


* **step 4:** Generate execution plan.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/04a5bc16-0f93-48cc-a4b5-b61735369e77" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/870b7c88-4fb7-472f-81d6-c338143e8fcd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fc963dc8-d107-46cb-ab12-14b995554284" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6c50276f-e637-43f4-ace1-a905c95d5a40" />


* **step 5:** Now run or apply the terraform script.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/48dab73a-1943-411f-8ece-f8438054cdd7" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3fd93a54-926d-4125-bdb1-1f821b894ecc" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/314ecad7-46c3-4053-a9ac-8d9801828fbd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4493deaf-4616-4073-8aca-4486b3892d5c" />



* **step 6:** Destroy or termination the instance.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/85e54928-5b45-43a6-9dda-bc7cb3115c35" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c6f505e9-bbab-4f48-9f13-7aaea789013c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9c957692-4f08-4983-952e-388f73e593df" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/573dfeaa-99a0-48ac-bc1d-f4ca0374adc4" />

















