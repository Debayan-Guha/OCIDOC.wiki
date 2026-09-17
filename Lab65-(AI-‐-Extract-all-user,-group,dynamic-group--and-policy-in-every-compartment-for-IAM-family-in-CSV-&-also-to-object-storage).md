# USER

**step 1:-** prompt

```txt
Write a complete, ready-to-run Python script using the official Oracle Cloud Infrastructure Python SDK (`oci`) to inspect and inventory all IAM Users across an OCI tenancy, export the structured metadata to a local CSV file with secured permissions (`0600`), and automatically upload that CSV file to an OCI Object Storage bucket.

### Environment & Authentication Context:
- Platform: OCI Code Editor / OCI Cloud Shell / Local Execution Environment.
- Authentication Strategy:
  - Implement dynamic fallback authentication:
    1. Primary: Local OCI configuration file (`oci.config.from_file()`).
    2. Fallback: Instance Principals (`oci.auth.signers.InstancePrincipalsSecurityTokenSigner()`).
- Configuration Variables (retrieved securely from environment variables):
  - `BUCKET_NAME`: Target OCI Object Storage bucket name where the CSV will be uploaded.
  - `OBJECT_STORAGE_NAMESPACE`: Object Storage Namespace (retrieved via environment variable or resolved dynamically via `get_namespace()`).
  - `OCI_USER_CSV_NAME`: Local export filename (default: `oci_users_inventory.csv`).

### Code Style & Annotation Requirements:
- Every function, logical section, and API interaction MUST be thoroughly commented line-by-line or section-by-section.
- Include detailed inline comments explaining EXACTLY what each step does (e.g., retrieving users, querying MFA TOTP devices, mapping group memberships with caching, formatting user capabilities, enforcing `0600` POSIX permissions, local CSV formatting, and direct `put_object()` API upload).

### Functional & Technical Requirements:

1. User Resource Metadata Extraction:
   Extract and structure the following attributes for every IAM user into specific CSV columns:
   - Profile Metadata: `user_name`, `user_id`, `email`, `description`
   - Creation Timestamp: `time_created` (Formatted in ISO-8601 UTC string format)
   - Security Settings: `mfa_activated` (Boolean status verified via TOTP devices check)
   - Access Profile: `capabilities` (Comma-separated string of active user capabilities)
   - Authorization: `group_memberships` (Comma-separated string of attached IAM Group names, utilizing caching to prevent redundant API calls)

2. API Resiliency, Pagination & Exponential Backoff:
   - Implement an SDK wrapper (`sdk_call_with_retries`) with retry logic and exponential backoff to handle transient network glitches, service errors, or rate limits (`429` / `5xx`).
   - Use `oci.pagination.list_call_get_all_results` across all listing API endpoints (`list_users`, `list_user_group_memberships`, `list_mfa_totp_devices`) to guarantee complete data collection.
   - Wrap SDK calls in robust try-except error handling to catch and log permission denials (`403`) or missing entities (`404`) without crashing script execution.

3. Secured File Output & Direct Object Storage Upload:
   - Enforce POSIX file security by writing the local CSV file using low-level file descriptor flags (`os.O_WRONLY | os.O_CREAT | os.O_TRUNC`) with strict `0600` permissions (Owner Read/Write only).
   - Write all aggregated user inventory records locally using Python's `csv.DictWriter`.
   - Validate destination bucket availability using `object_storage_client.get_bucket()`.
   - Upload the generated file directly to OCI Object Storage using `object_storage_client.put_object()`.
   - Print clear terminal status logs confirming local file creation (with full absolute path) and successful Object Storage upload details (HTTP status, bucket name, namespace, and target object key).
```




**step 2:-**

```py
#!/usr/bin/env python3
"""
OCI IAM Users Inventory Script

Description:
    Inspects and inventories all IAM users in an OCI tenant (or specific identity context),
    extracts key metadata (including MFA status, user capabilities, and group memberships),
    writes the records to a local CSV file with strict POSIX permissions (0600),
    and uploads the resulting file to an OCI Object Storage bucket.

Environment Variables:
    - BUCKET_NAME: Target Object Storage bucket name (Required for upload).
    - OBJECT_STORAGE_NAMESPACE: Target namespace (Optional; resolved automatically if omitted).
    - OCI_USER_CSV_NAME: Output local CSV file name (Optional; default: "oci_users_inventory.csv").
"""

import csv
import os
import sys
import time
from datetime import datetime
import oci

# -----------------------------------------------------------------------------
# Configuration & Environment Variables
# -----------------------------------------------------------------------------
BUCKET_NAME = os.environ.get("BUCKET_NAME", "<REPLACE_WITH_BUCKET_NAME>")
OBJECT_STORAGE_NAMESPACE = os.environ.get("OBJECT_STORAGE_NAMESPACE", "")
CSV_FILENAME = "<REPLACE_WITH_FILE_NAME_WITH_EXTENSION (.csv)>"


# -----------------------------------------------------------------------------
# Authentication Setup
# -----------------------------------------------------------------------------
def get_oci_clients():
    """
    Initializes and returns OCI SDK clients using a dynamic authentication strategy.
    
    Primary: Local configuration file (~/.oci/config).
    Fallback: Instance Principals (for OCI Cloud Shell, Code Editor, or Compute instances).
    
    Returns:
        tuple: (identity_client, object_storage_client, tenancy_id)
    """
    print("[INFO] Initializing OCI SDK Authentication...")
    
    try:
        # Step 1: Attempt local OCI config file authentication
        config = oci.config.from_file()
        signer = None
        tenancy_id = config.get("tenancy")
        print("[INFO] Authenticated using local OCI configuration file (~/.oci/config).")
    except Exception as config_err:
        print(f"[WARN] Local config file authentication failed ({config_err}). Falling back to Instance Principals...")
        try:
            # Step 2: Fallback to Instance Principals authentication
            signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
            config = {}
            tenancy_id = signer.tenancy_id
            print("[INFO] Authenticated using OCI Instance Principals.")
        except Exception as auth_err:
            print(f"[CRITICAL] Authentication failed for both Local Config and Instance Principals: {auth_err}")
            sys.exit(1)

    # Initialize client instances with appropriate config/signer
    if signer:
        identity_client = oci.identity.IdentityClient(config={}, signer=signer)
        object_storage_client = oci.object_storage.ObjectStorageClient(config={}, signer=signer)
    else:
        identity_client = oci.identity.IdentityClient(config)
        object_storage_client = oci.object_storage.ObjectStorageClient(config)

    return identity_client, object_storage_client, tenancy_id


# -----------------------------------------------------------------------------
# API Resiliency & Retry Logic Wrapper
# -----------------------------------------------------------------------------
def sdk_call_with_retries(sdk_func, *args, max_retries=5, initial_delay=2, **kwargs):
    """
    Wraps OCI SDK API calls with exponential backoff retry logic to safely handle
    rate limiting (HTTP 429) and transient server errors (HTTP 5xx).
    """
    delay = initial_delay
    for attempt in range(1, max_retries + 1):
        try:
            return sdk_func(*args, **kwargs)
        except oci.exceptions.ServiceError as e:
            # Retry on Rate Limit (429) or Server Side Errors (5xx)
            if e.status in [429] or e.status >= 500:
                if attempt == max_retries:
                    print(f"[ERROR] API call failed after {max_retries} attempts: {e.message}")
                    raise e
                print(f"[WARN] Service error {e.status} encountered. Retrying in {delay} seconds (Attempt {attempt}/{max_retries})...")
                time.sleep(delay)
                delay *= 2  # Exponential backoff
            else:
                # Do not retry client side errors (400, 401, 403, 404, etc.)
                raise e


# -----------------------------------------------------------------------------
# User Metadata Processing Logic
# -----------------------------------------------------------------------------
def format_capabilities(capabilities):
    """
    Converts user capabilities object into a clean, comma-separated string format.
    """
    if not capabilities:
        return "None"

    enabled = []
    if getattr(capabilities, "can_use_api_keys", False):
        enabled.append("API Keys")
    if getattr(capabilities, "can_use_auth_tokens", False):
        enabled.append("Auth Tokens")
    if getattr(capabilities, "can_use_smtp_credentials", False):
        enabled.append("SMTP Credentials")
    if getattr(capabilities, "can_use_db_credentials", False):
        enabled.append("DB Credentials")
    if getattr(capabilities, "can_use_oauth2_client_credentials", False):
        enabled.append("OAuth2 Credentials")
    if getattr(capabilities, "can_use_console_password", False):
        enabled.append("Console Password")

    return ", ".join(enabled) if enabled else "None"


def get_user_group_memberships(identity_client, tenancy_id, user_id, group_cache):
    """
    Fetches group memberships for a specific user ID using pagination.
    Uses an in-memory cache for group names to minimize redundant API calls.
    """
    group_names = []
    try:
        # Retrieve all user-group memberships
        memberships = oci.pagination.list_call_get_all_results(
            identity_client.list_user_group_memberships,
            compartment_id=tenancy_id,
            user_id=user_id
        ).data

        for membership in memberships:
            group_id = membership.group_id
            
            # Resolve group name via cache or API lookup
            if group_id not in group_cache:
                try:
                    group_res = sdk_call_with_retries(identity_client.get_group, group_id=group_id)
                    group_cache[group_id] = group_res.data.name
                except Exception as e:
                    print(f"[WARN] Failed to fetch group name for Group OCID {group_id}: {e}")
                    group_cache[group_id] = "Unknown Group"

            group_names.append(group_cache[group_id])

    except Exception as e:
        print(f"[WARN] Failed to fetch group memberships for User OCID {user_id}: {e}")

    return ", ".join(group_names) if group_names else "None"


def get_user_mfa_status(identity_client, user_id):
    """
    Checks if Multi-Factor Authentication (MFA) is activated for a specific user.
    """
    try:
        mfa_devices = oci.pagination.list_call_get_all_results(
            identity_client.list_mfa_totp_devices,
            user_id=user_id
        ).data
        
        # User has MFA enabled if at least one active TOTP device exists
        return any(getattr(device, "is_activated", True) for device in mfa_devices)
    except Exception as e:
        print(f"[WARN] Could not retrieve MFA status for user {user_id}: {e}")
        return False


def collect_user_inventory(identity_client, tenancy_id):
    """
    Iterates through all users in the tenancy and compiles their structured metadata.
    """
    print(f"[INFO] Collecting user inventory across Tenancy OCID: {tenancy_id}...")
    user_inventory = []
    group_cache = {}

    try:
        # Retrieve all IAM users with automatic SDK pagination
        all_users = oci.pagination.list_call_get_all_results(
            identity_client.list_users,
            compartment_id=tenancy_id
        ).data

        print(f"[INFO] Found {len(all_users)} user records. Fetching individual details...")

        for user in all_users:
            # Process ISO-8601 formatted creation timestamp
            time_created = user.time_created.strftime("%Y-%m-%dT%H:%M:%SZ") if user.time_created else "N/A"

            # Resolve MFA activation status
            mfa_status = get_user_mfa_status(identity_client, user.id)

            # Resolve capability string
            capabilities_str = format_capabilities(user.capabilities)

            # Resolve Group Memberships
            group_memberships_str = get_user_group_memberships(
                identity_client=identity_client,
                tenancy_id=tenancy_id,
                user_id=user.id,
                group_cache=group_cache
            )

            record = {
                "user_name": user.name,
                "user_id": user.id,
                "email": user.email if user.email else "N/A",
                "description": user.description if user.description else "N/A",
                "time_created": time_created,
                "mfa_activated": mfa_status,
                "capabilities": capabilities_str,
                "group_memberships": group_memberships_str
            }
            user_inventory.append(record)

    except Exception as e:
        print(f"[ERROR] Failed during user inventory extraction: {e}")
        sys.exit(1)

    return user_inventory


# -----------------------------------------------------------------------------
# Secured Local CSV Export
# -----------------------------------------------------------------------------
def export_to_csv(data, filename):
    """
    Writes records to a CSV file enforcing POSIX file permissions 0600 (Owner Read/Write).
    """
    fieldnames = [
        "user_name",
        "user_id",
        "email",
        "description",
        "time_created",
        "mfa_activated",
        "capabilities",
        "group_memberships"
    ]

    abs_path = os.path.abspath(filename)
    print(f"[INFO] Writing CSV inventory file locally with permission mode 0600: {abs_path}")

    # Use os.open to set secure 0600 file permissions upon file creation
    flags = os.O_WRONLY | os.O_CREAT | os.O_TRUNC
    mode = 0o600  # Read/Write for owner only

    try:
        file_descriptor = os.open(abs_path, flags, mode)
        with os.fdopen(file_descriptor, "w", newline="", encoding="utf-8") as csv_file:
            writer = csv.DictWriter(csv_file, fieldnames=fieldnames)
            writer.writeheader()
            writer.writerows(data)
        print(f"[SUCCESS] Exported {len(data)} user records to local CSV file: {abs_path}")
    except Exception as e:
        print(f"[ERROR] Failed writing CSV output file: {e}")
        sys.exit(1)

    return abs_path


# -----------------------------------------------------------------------------
# OCI Object Storage Direct Upload
# -----------------------------------------------------------------------------
def upload_to_object_storage(object_storage_client, filepath, bucket_name, namespace=None):
    """
    Uploads the generated local file directly to specified OCI Object Storage bucket.
    """
    if not bucket_name:
        print("[WARN] Environment variable BUCKET_NAME is not configured. Skipping Object Storage upload.")
        return

    # Determine dynamic namespace if not provided explicitly
    if not namespace:
        try:
            print("[INFO] Fetching Object Storage namespace dynamically...")
            namespace = object_storage_client.get_namespace().data
            print(f"[INFO] Detected Namespace: {namespace}")
        except Exception as e:
            print(f"[ERROR] Could not resolve Object Storage namespace: {e}")
            return

    # Validate existence of target bucket before upload
    try:
        print(f"[INFO] Verifying availability of bucket '{bucket_name}' in namespace '{namespace}'...")
        sdk_call_with_retries(
            object_storage_client.get_bucket,
            namespace_name=namespace,
            bucket_name=bucket_name
        )
    except Exception as e:
        print(f"[ERROR] Target bucket validation failed for '{bucket_name}': {e}")
        return

    filename = os.path.basename(filepath)
    print(f"[INFO] Starting upload of file '{filename}' to Object Storage bucket '{bucket_name}'...")

    try:
        # Perform stream/file put object payload execution
        with open(filepath, "rb") as file_data:
            response = sdk_call_with_retries(
                object_storage_client.put_object,
                namespace_name=namespace,
                bucket_name=bucket_name,
                object_name=filename,
                put_object_body=file_data
            )

        print("[SUCCESS] Object uploaded successfully!")
        print(f"  - HTTP Status Code: {response.status}")
        print(f"  - Target Bucket: {bucket_name}")
        print(f"  - Object Key Name: {filename}")
        print(f"  - Namespace: {namespace}")

    except Exception as e:
        print(f"[ERROR] Failed to upload object file to Object Storage: {e}")


# -----------------------------------------------------------------------------
# Main Execution Pipeline
# -----------------------------------------------------------------------------
def main():
    print("=================================================================")
    print("           OCI IAM Users Inventory Automation Tool               ")
    print("=================================================================")

    # Initialize SDK Authentication Clients
    identity_client, object_storage_client, tenancy_id = get_oci_clients()

    # Extract user inventory metadata
    inventory_data = collect_user_inventory(
        identity_client=identity_client,
        tenancy_id=tenancy_id
    )

    # Persist data locally to secure CSV file (0600)
    csv_path = export_to_csv(inventory_data, CSV_FILENAME)

    # Stream output file to target Object Storage bucket
    upload_to_object_storage(
        object_storage_client=object_storage_client,
        filepath=csv_path,
        bucket_name=BUCKET_NAME,
        namespace=OBJECT_STORAGE_NAMESPACE
    )

    print("=================================================================")
    print("[COMPLETED] OCI Users inventory job finished successfully.")
    print("=================================================================")


if __name__ == "__main__":
    main()
```



**step 3:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a48c02f1-ce03-47ad-8166-18eb8cc758ad" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/669f8f11-404e-4985-98b6-b4ec0ae1cc72" />


**step 4:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1da99fc3-cc2b-48f3-af19-be3f8138d829" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c5694d74-4c90-4422-9294-94ef6a6daa02" />

| user_name | user_id | email | description | time_created | mfa_activated | capabilities | group_memberships |
|---|---|---|---|---|---|---|---|
| anjaneesinghk2004@gmail.com | ocid1.user.oc1..aaaaaaaa4xh23op6bknwvdt4akx4ny2e6hitpidk5zuyz6ndajo3vefmzmpq | anjaneesinghk2004@gmail.com | N/A | 2026-09-14T08:49:54Z | False | API Keys, Auth Tokens, SMTP Credentials, DB Credentials, Console Password | Administrators |
| upskillincloud@sha-infotech.com | ocid1.user.oc1..aaaaaaaagykf6lk7eq7ef5eawns24o7zzcec2mgzimd7lfwtnsbprfgs5f7a | upskillincloud@sha-infotech.com | N/A | 2026-09-13T14:32:09Z | False | API Keys, Auth Tokens, SMTP Credentials, DB Credentials, Console Password | Administrators |
| kumaranimesh3@gmail.com | ocid1.user.oc1..aaaaaaaab3cjca5d6p2trgbuxq4aytdxlnh6yjk2nb66h3pa3j4clkafq5qq | kumaranimesh3@gmail.com | N/A | 2026-03-28T09:47:19Z | False | API Keys, Auth Tokens, SMTP Credentials, DB Credentials, Console Password | Administrators |
| online@sha-infotech.com | ocid1.user.oc1..aaaaaaaakzzc72x7jetznvr4avnsabk7smgeyu3u6isxvaqdrwz7ubxi22da | online@sha-infotech.com | N/A | 2026-09-13T14:34:13Z | False | API Keys, Auth Tokens, SMTP Credentials, DB Credentials, Console Password | Administrators |
| santoshtandale15@gmail.com | ocid1.user.oc1..aaaaaaaa5ltbzb5mgycgd3ntr32ibg3qihiscfhbijm7f265o4jixjxppm2a | santoshtandale15@gmail.com | N/A | 2026-09-14T09:16:22Z | False | API Keys, Auth Tokens, SMTP Credentials, DB Credentials, Console Password | St_practice2_group |
| debayanguha03@gmail.com | ocid1.user.oc1..aaaaaaaagqm3tyhzcz6yjw5ioku7mrk2nky4a63cx3g7gdjwfdndumstuyhq | debayanguha03@gmail.com | N/A | 2026-09-15T06:25:38Z | False | API Keys, Auth Tokens, SMTP Credentials, DB Credentials, Console Password | St_practice1_group |
| Er.ATKhan9008@gmail.com | ocid1.user.oc1..aaaaaaaats5m2kohjgktbp7jk52jm5p2xqeb5svanbm5fmsunr3qfzlkogdq | Er.ATKhan9008@gmail.com | N/A | 2026-09-15T06:24:02Z | False | API Keys, Auth Tokens, SMTP Credentials, DB Credentials, Console Password | St_practice5_group |
| pawanb757@gmail.com | ocid1.user.oc1..aaaaaaaafeid7qh45a2vyg5lgbiy2vrwjklo64kphbhne7uaumgqqnf2tiqa | pawanb757@gmail.com | N/A | 2026-09-14T09:14:32Z | False | API Keys, Auth Tokens, SMTP Credentials, DB Credentials, Console Password | St_practice3_group |




# POLICY

**step 1:-**

```txt
Write a complete, ready-to-run Python script using the official Oracle Cloud Infrastructure Python SDK (`oci`) to inspect and inventory all IAM Policies across an OCI compartment hierarchy, export the structured metadata to a local CSV file with secured permissions (`0600`), and automatically upload that CSV file to an OCI Object Storage bucket.

### Environment & Authentication Context:
- Platform: OCI Code Editor / OCI Cloud Shell / Local Execution Environment.
- Authentication Strategy:
  - Implement dynamic fallback authentication:
    1. Primary: Local OCI configuration file (`oci.config.from_file()`).
    2. Fallback: Instance Principals (`oci.auth.signers.InstancePrincipalsSecurityTokenSigner()`).
- Configuration Variables (retrieved securely from environment variables):
  - `PARENT_COMPARTMENT_OCID`: Target root compartment or tenancy OCID to initiate policy discovery. Include a validation check to ensure it starts with `ocid1.tenancy.` or `ocid1.compartment.`.
  - `BUCKET_NAME`: Target OCI Object Storage bucket name where the CSV will be uploaded.
  - `OBJECT_STORAGE_NAMESPACE`: Object Storage Namespace (retrieved via environment variable or resolved dynamically via `get_namespace()`).
  - `OCI_POLICY_CSV_NAME`: Local export filename (default: `oci_policy_inventory.csv`).

### Code Style & Annotation Requirements:
- Every function, logical section, and API interaction MUST be thoroughly commented line-by-line or section-by-section.
- Include detailed inline comments explaining EXACTLY what each step does (e.g., recursive compartment discovery, error-handled policy enumeration, string formatting of policy statements, POSIX file permission handling, local `csv.DictWriter` generation, bucket validation, and direct `put_object()` API upload).

### Functional & Technical Requirements:

1. Target Policy Resource Attributes:
   Extract and structure the following exact attributes into specific CSV columns:
   - `policy_name`: Name of the IAM Policy
   - `policy_id`: Full OCID of the Policy
   - `compartment_name`: Display name of the compartment where the policy is defined
   - `compartment_id`: OCID of the compartment containing the policy
   - `description`: Textual description of the policy
   - `statements`: Pipe-delimited string (`statement1 | statement2`) combining all policy statement rules
   - `time_created`: ISO-8601 UTC timestamp of creation

2. Compartment Traversal & Exception Guardrails:
   - Perform a recursive compartment discovery starting from `PARENT_COMPARTMENT_OCID` using `oci.pagination.list_call_get_all_results`.
   - Implement localized `try-except` blocks around `list_policies` calls per compartment so that access denials (`403 Forbidden`) or missing resources on specific sub-compartments do not halt script execution or prevent full reporting on accessible compartments.

3. API Resiliency & Exponential Backoff:
   - Implement an SDK wrapper (`sdk_call_with_retries`) with retry logic and exponential backoff to handle transient network glitches, service errors, or rate limits (`429` / `5xx`).
   - Use `oci.pagination.list_call_get_all_results` across all listing API endpoints (`list_compartments`, `list_policies`) to guarantee complete data collection without pagination truncation.

4. Secured File Output & Object Storage Upload:
   - Enforce POSIX file security by creating and writing the local CSV file using low-level file descriptor flags (`os.O_WRONLY | os.O_CREAT | os.O_TRUNC`) with strict `0600` permissions (Owner Read/Write only).
   - Validate target bucket existence using `object_storage_client.get_bucket()`.
   - Upload the generated file directly to OCI Object Storage using `object_storage_client.put_object()`.
   - Output terminal logs indicating progress, absolute CSV path, and successful upload metadata (HTTP response status, bucket name, namespace, and object key).
```


**step 2:-**

```py
#!/usr/bin/env python3
"""
OCI IAM Policy Inventory Script

Description:
    Recursively discovers all compartments under a parent compartment OCID,
    extracts metadata and policy statements for all defined IAM policies,
    writes the records to a local CSV file with strict POSIX permissions (0600),
    and uploads the resulting file to an OCI Object Storage bucket.

Environment Variables:
    - PARENT_COMPARTMENT_OCID: Target root/parent compartment OCID (Required).
    - BUCKET_NAME: Target Object Storage bucket name (Required for upload).
    - OBJECT_STORAGE_NAMESPACE: Target namespace (Optional; resolved automatically if omitted).
    - OCI_POLICY_CSV_NAME: Output local CSV file name (Optional; default: "oci_policy_inventory.csv").
"""

import csv
import os
import sys
import time
from datetime import datetime
import oci

# -----------------------------------------------------------------------------
# Configuration & Environment Variables
# -----------------------------------------------------------------------------
PARENT_COMPARTMENT_OCID = os.environ.get(
    "PARENT_COMPARTMENT_OCID", 
    "<REPLACE_WITH_APP_COMPARTMENT_OCID>"
)
BUCKET_NAME = os.environ.get("BUCKET_NAME", "<REPLACE_WITH_BUCKET_NAME>")
OBJECT_STORAGE_NAMESPACE = os.environ.get("OBJECT_STORAGE_NAMESPACE", "")
CSV_FILENAME = "<REPLACE_WITH_FILE_NAME_WITH_EXTENSION (.csv)>"

# -----------------------------------------------------------------------------
# Authentication Setup
# -----------------------------------------------------------------------------
def get_oci_clients():
    """
    Initializes and returns OCI SDK clients using a dynamic authentication strategy.
    
    Primary: Local configuration file (~/.oci/config).
    Fallback: Instance Principals (for OCI Cloud Shell, Code Editor, or Compute instances).
    
    Returns:
        tuple: (identity_client, object_storage_client)
    """
    print("[INFO] Initializing OCI SDK Authentication...")
    
    try:
        # Step 1: Attempt local OCI config file authentication
        config = oci.config.from_file()
        signer = None
        print("[INFO] Authenticated using local OCI configuration file (~/.oci/config).")
    except Exception as config_err:
        print(f"[WARN] Local config file authentication failed ({config_err}). Falling back to Instance Principals...")
        try:
            # Step 2: Fallback to Instance Principals authentication
            signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
            config = {}
            print("[INFO] Authenticated using OCI Instance Principals.")
        except Exception as auth_err:
            print(f"[CRITICAL] Authentication failed for both Local Config and Instance Principals: {auth_err}")
            sys.exit(1)

    # Initialize client instances with appropriate config/signer
    if signer:
        identity_client = oci.identity.IdentityClient(config={}, signer=signer)
        object_storage_client = oci.object_storage.ObjectStorageClient(config={}, signer=signer)
    else:
        identity_client = oci.identity.IdentityClient(config)
        object_storage_client = oci.object_storage.ObjectStorageClient(config)

    return identity_client, object_storage_client


# -----------------------------------------------------------------------------
# API Resiliency & Retry Logic Wrapper
# -----------------------------------------------------------------------------
def sdk_call_with_retries(sdk_func, *args, max_retries=5, initial_delay=2, **kwargs):
    """
    Wraps OCI SDK API calls with exponential backoff retry logic to safely handle
    rate limiting (HTTP 429) and transient server errors (HTTP 5xx).
    """
    delay = initial_delay
    for attempt in range(1, max_retries + 1):
        try:
            return sdk_func(*args, **kwargs)
        except oci.exceptions.ServiceError as e:
            # Retry on Rate Limit (429) or Server Side Errors (5xx)
            if e.status in [429] or e.status >= 500:
                if attempt == max_retries:
                    print(f"[ERROR] API call failed after {max_retries} attempts: {e.message}")
                    raise e
                print(f"[WARN] Service error {e.status} encountered. Retrying in {delay} seconds (Attempt {attempt}/{max_retries})...")
                time.sleep(delay)
                delay *= 2  # Exponential backoff
            else:
                # Do not retry client side errors (400, 401, 403, 404, etc.)
                raise e


# -----------------------------------------------------------------------------
# Recursive Compartment Tree Traversal
# -----------------------------------------------------------------------------
def get_all_compartments(identity_client, root_compartment_id):
    """
    Recursively discovers all active child compartments descending from root_compartment_id.
    
    Returns:
        dict: Mapping of compartment OCID to compartment Name.
    """
    print(f"[INFO] Fetching root compartment details for OCID: {root_compartment_id}")
    compartments = {}

    try:
        # Fetch root compartment details to capture its name
        root_comp = sdk_call_with_retries(
            identity_client.get_compartment,
            compartment_id=root_compartment_id
        ).data
        compartments[root_comp.id] = root_comp.name
    except Exception as e:
        print(f"[WARN] Could not retrieve root compartment name ({e}). Falling back to 'ROOT_OR_PARENT'.")
        compartments[root_compartment_id] = "ROOT_OR_PARENT"

    print("[INFO] Recursively discovering nested child compartments...")
    try:
        # Retrieve all descendant child compartments
        child_compartments = oci.pagination.list_call_get_all_results(
            identity_client.list_compartments,
            compartment_id=root_compartment_id,
            compartment_id_in_subtree=True,
            access_level="ACCESSIBLE"
        ).data

        for comp in child_compartments:
            if comp.lifecycle_state == oci.identity.models.Compartment.LIFECYCLE_STATE_ACTIVE:
                compartments[comp.id] = comp.name

        print(f"[INFO] Total active compartments mapped: {len(compartments)}")
    except Exception as e:
        print(f"[ERROR] Failed during compartment discovery: {e}")
        sys.exit(1)

    return compartments


# -----------------------------------------------------------------------------
# Policy Enumeration Logic
# -----------------------------------------------------------------------------
def collect_policy_inventory(identity_client, compartment_map):
    """
    Iterates through all mapped compartments and compiles metadata for all defined policies.
    """
    print("[INFO] Collecting IAM Policy inventory across all mapped compartments...")
    policy_inventory = []

    for comp_id, comp_name in compartment_map.items():
        try:
            # Retrieve policies for current compartment with automatic pagination
            policies = oci.pagination.list_call_get_all_results(
                identity_client.list_policies,
                compartment_id=comp_id
            ).data

            for policy in policies:
                if policy.lifecycle_state != oci.identity.models.Policy.LIFECYCLE_STATE_ACTIVE:
                    continue

                # Format creation timestamp in ISO-8601 UTC
                time_created = policy.time_created.strftime("%Y-%m-%dT%H:%M:%SZ") if policy.time_created else "N/A"

                # Combine multiple policy statements into a single pipe-delimited string
                statements_str = " | ".join(policy.statements) if policy.statements else ""

                record = {
                    "policy_name": policy.name,
                    "policy_id": policy.id,
                    "compartment_name": comp_name,
                    "compartment_id": comp_id,
                    "description": policy.description if policy.description else "N/A",
                    "statements": statements_str,
                    "time_created": time_created
                }
                policy_inventory.append(record)

        except oci.exceptions.ServiceError as e:
            print(f"[WARN] Failed to list policies in compartment '{comp_name}' ({comp_id}): {e.message}")
        except Exception as e:
            print(f"[WARN] Unexpected error querying policies in compartment '{comp_name}': {e}")

    print(f"[INFO] Discovered {len(policy_inventory)} total active IAM policies.")
    return policy_inventory


# -----------------------------------------------------------------------------
# Secured Local CSV Export
# -----------------------------------------------------------------------------
def export_to_csv(data, filename):
    """
    Writes records to a CSV file enforcing POSIX file permissions 0600 (Owner Read/Write).
    """
    fieldnames = [
        "policy_name",
        "policy_id",
        "compartment_name",
        "compartment_id",
        "description",
        "statements",
        "time_created"
    ]

    abs_path = os.path.abspath(filename)
    print(f"[INFO] Writing CSV inventory file locally with permission mode 0600: {abs_path}")

    # Use os.open to set secure 0600 file permissions upon file creation
    flags = os.O_WRONLY | os.O_CREAT | os.O_TRUNC
    mode = 0o600  # Read/Write for owner only

    try:
        file_descriptor = os.open(abs_path, flags, mode)
        with os.fdopen(file_descriptor, "w", newline="", encoding="utf-8") as csv_file:
            writer = csv.DictWriter(csv_file, fieldnames=fieldnames)
            writer.writeheader()
            writer.writerows(data)
        print(f"[SUCCESS] Exported {len(data)} policy records to local CSV file: {abs_path}")
    except Exception as e:
        print(f"[ERROR] Failed writing CSV output file: {e}")
        sys.exit(1)

    return abs_path


# -----------------------------------------------------------------------------
# OCI Object Storage Direct Upload
# -----------------------------------------------------------------------------
def upload_to_object_storage(object_storage_client, filepath, bucket_name, namespace=None):
    """
    Uploads the generated local file directly to specified OCI Object Storage bucket.
    """
    if not bucket_name:
        print("[WARN] Environment variable BUCKET_NAME is not configured. Skipping Object Storage upload.")
        return

    # Determine dynamic namespace if not provided explicitly
    if not namespace:
        try:
            print("[INFO] Fetching Object Storage namespace dynamically...")
            namespace = object_storage_client.get_namespace().data
            print(f"[INFO] Detected Namespace: {namespace}")
        except Exception as e:
            print(f"[ERROR] Could not resolve Object Storage namespace: {e}")
            return

    # Validate existence of target bucket before upload
    try:
        print(f"[INFO] Verifying availability of bucket '{bucket_name}' in namespace '{namespace}'...")
        sdk_call_with_retries(
            object_storage_client.get_bucket,
            namespace_name=namespace,
            bucket_name=bucket_name
        )
    except Exception as e:
        print(f"[ERROR] Target bucket validation failed for '{bucket_name}': {e}")
        return

    filename = os.path.basename(filepath)
    print(f"[INFO] Starting upload of file '{filename}' to Object Storage bucket '{bucket_name}'...")

    try:
        # Perform stream/file put object payload execution
        with open(filepath, "rb") as file_data:
            response = sdk_call_with_retries(
                object_storage_client.put_object,
                namespace_name=namespace,
                bucket_name=bucket_name,
                object_name=filename,
                put_object_body=file_data
            )

        print("[SUCCESS] Object uploaded successfully!")
        print(f"  - HTTP Status Code: {response.status}")
        print(f"  - Target Bucket: {bucket_name}")
        print(f"  - Object Key Name: {filename}")
        print(f"  - Namespace: {namespace}")

    except Exception as e:
        print(f"[ERROR] Failed to upload object file to Object Storage: {e}")


# -----------------------------------------------------------------------------
# Main Execution Pipeline
# -----------------------------------------------------------------------------
def main():
    print("=================================================================")
    print("          OCI IAM Policy Inventory Automation Tool               ")
    print("=================================================================")

    if not PARENT_COMPARTMENT_OCID:
        print("[CRITICAL] Environment variable PARENT_COMPARTMENT_OCID is missing.")
        sys.exit(1)

    # Initialize SDK Authentication Clients
    identity_client, object_storage_client = get_oci_clients()

    # Discover target compartment and all nested child compartments
    compartment_map = get_all_compartments(
        identity_client=identity_client,
        root_compartment_id=PARENT_COMPARTMENT_OCID
    )

    # Extract policy inventory metadata
    inventory_data = collect_policy_inventory(
        identity_client=identity_client,
        compartment_map=compartment_map
    )

    # Persist data locally to secure CSV file (0600)
    csv_path = export_to_csv(inventory_data, CSV_FILENAME)

    # Stream output file to target Object Storage bucket
    upload_to_object_storage(
        object_storage_client=object_storage_client,
        filepath=csv_path,
        bucket_name=BUCKET_NAME,
        namespace=OBJECT_STORAGE_NAMESPACE
    )

    print("=================================================================")
    print("[COMPLETED] OCI Policy inventory job finished successfully.")
    print("=================================================================")


if __name__ == "__main__":
    main()
```



**step 3:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/860e2cc6-be58-4b6d-9437-a84477c141d1" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f836d8d6-b292-4e2f-b719-0ac68c83674d" />



**step 4:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a611965d-8382-4db7-9ae6-488556dfb327" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fa182897-3c07-43ff-981c-08026338ab64" />

| policy_name | policy_id | compartment_name | compartment_id | description | statements | time_created |
|---|---|---|---|---|---|---|
| console-iam-policy-20260503-0013 | ocid1.policy.oc1..aaaaaaaa7vfxjpc6gfeoczfgftcnrrvmke3ukqcafuwnkd2m3d56ocryeo2q | ociconnect | ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq | IAM policy statements created by the Console | Allow service objectstorage-us-ashburn-1 to manage object-family in tenancy | 2026-09-14T09:10:18Z |
| GenAI_Policy | ocid1.policy.oc1..aaaaaaaagedxeikxoeqoym3ejrmz7vnawc7kp7c5xhoy2btuj3ryfdurettq | ociconnect | ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq | Policy related to GenAI | Allow dynamic-group genai-dg to manage agent-family in tenancy \| Allow dynamic-group genai-dg to manage genai-agent-family in tenancy \| Allow dynamic-group genai-dg to manage object-family in tenancy \| Allow dynamic-group genai-dg to use genai-agent-family in tenancy \| Allow dynamic-group genai-dg to use virtual-network-family in tenancy \| Allow service FaaS to use virtual-network-family in tenancy \| Allow any-user to use functions-family in tenancy where request.principal.type='ApiGateway' \| allow dynamic-group genai-dg to manage fn-invocation in tenancy \| allow dynamic-group genai-dg to manage fn-function in tenancy \| allow dynamic-group genai-dg to manage object-family in tenancy \| Allow dynamic-group genai-dg to manage buckets in tenancy \| Allow dynamic-group genai-dg to manage objects in tenancy \| Allow service cloudevents to use functions-family in tenancy \| Allow service FaaS to use repos in tenancy \| Allow dynamic-group genai-dg to inspect compartments in tenancy \| Allow dynamic-group genai-dg to read instance-family in tenancy \| allow dynamic-group genai-dg to read virtual-network-family in tenancy \| allow dynamic-group genai-dg to read volume-family in tenancy \| allow dynamic-group genai-dg to read all-resources in tenancy \| allow any-user to read all-resources in tenancy \| Allow dynamic-group genai-dg to use functions-family in tenancy | 2026-09-15T06:33:05Z |
| IAMDenyPolicy | ocid1.policy.oc1..aaaaaaaazerg4guvljrd3hwilw4wunv6nn5twkp5yoisxdhuzsn6sanhxphq | ociconnect | ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq | This policy blocks everyone except the default administrator group from creating Deny policies | deny any-user to manage policies in tenancy where all {target.policy.type = 'deny', request.principal.id != 'ocid1.user.oc1..aaaaaaaa4xh23op6bknwvdt4akx4ny2e6hitpidk5zuyz6ndajo3vefmzmpq',request.principal.id != 'ocid1.user.oc1..aaaaaaaakzzc72x7jetznvr4avnsabk7smgeyu3u6isxvaqdrwz7ubxi22da',request.principal.id !='ocid1.user.oc1..aaaaaaaagykf6lk7eq7ef5eawns24o7zzcec2mgzimd7lfwtnsbprfgs5f7a',request.principal.id !='ocid1.user.oc1..aaaaaaaab3cjca5d6p2trgbuxq4aytdxlnh6yjk2nb66h3pa3j4clkafq5qq'} \| Deny group St_practicegroup, St_practice1_group, St_practice2_group, St_practice3_group, St_practice4_group, St_practice5_group, St_practice6_group, St_practice7_group, St_practice8_group to use groups in tenancy where target.group.name = 'Administrators' \| Deny group St_practicegroup, St_practice1_group, St_practice2_group, St_practice3_group, St_practice4_group, St_practice5_group, St_practice6_group, St_practice7_group,St_practice8_group to use users in tenancy where target.group.name = 'Administrators' \| Deny group St_practicegroup, St_practice1_group, St_practice2_group, St_practice3_group, St_practice4_group, St_practice5_group, St_practice6_group, St_practice7_group,St_practice8_group to manage policies in tenancy where target.policy.created-by != request.user.id | 2026-09-14T09:01:17Z |
| St_practice8_group_policy | ocid1.policy.oc1..aaaaaaaak77py24bf55hmv56rpjccyjtfvvzgq26bdm3hubeosfwpx3dnxfq | ociconnect | ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq | St_practice8_group_policy | Allow group St_practice8_group to manage all-resources in compartment Hub_Compartment \| Allow group St_practice8_group to manage dynamic-groups in tenancy \| Allow group St_practice8_group to manage identity-providers in tenancy \| Allow group St_practice8_group to manage policies in tenancy \| deny any-user to manage policies in tenancy where all {target.policy.type = 'deny', request.principal.id != 'ocid1.user.oc1..aaaaaaaa4xh23op6bknwvdt4akx4ny2e6hitpidk5zuyz6ndajo3vefmzmpq',request.principal.id != 'ocid1.user.oc1..aaaaaaaakzzc72x7jetznvr4avnsabk7smgeyu3u6isxvaqdrwz7ubxi22da',request.principal.id !='ocid1.user.oc1..aaaaaaaagykf6lk7eq7ef5eawns24o7zzcec2mgzimd7lfwtnsbprfgs5f7a',request.principal.id !='ocid1.user.oc1..aaaaaaaab3cjca5d6p2trgbuxq4aytdxlnh6yjk2nb66h3pa3j4clkafq5qq'} | 2026-09-14T09:11:47Z |
| St_Rootpolicy | ocid1.policy.oc1..aaaaaaaalwdulzeuh35tb35bl2ardfd7o7kgc7iflatsusjeib5f37ufgkpq | ociconnect | ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq | Policy for st practice | Allow any-group to use cloud-shell in tenancy \| Allow any-group to use cloud-shell-public-network in tenancy \| Allow any-group to manage vn-path-analyzer-test in tenancy \| Allow any-group to manage groups in tenancy where request.operation != 'CreateGroup' \| Allow any-group to manage users in tenancy where request.operation != 'CreateUser' \| Allow any-user to read announcements in tenancy \| Allow group St_practicegroup, St_practice1_group, St_practice2_group, St_practice3_group, St_practice4_group, St_practice5_group, St_practice6_group, St_practice7_group to use tag-namespaces in tenancy \| Allow group St_practicegroup, St_practice1_group, St_practice2_group, St_practice3_group, St_practice4_group, St_practice5_group, St_practice6_group, St_practice7_group to manage dynamic-groups in tenancy where request.permission != 'DYNAMIC_GROUP_DELETE' | 2026-09-13T15:47:43Z |
| Tenant Admin Policy | ocid1.policy.oc1..aaaaaaaal7icxcey5oqri5o2djpafvztaggd5aoxjswhn2aht4ekt7gdoy7a | ociconnect | ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq | Tenant Admin Policy | ALLOW GROUP Administrators to manage all-resources IN TENANCY | 2026-03-28T09:47:52Z |
| VNPA-Tenancy-Policy | ocid1.policy.oc1..aaaaaaaaxsipdmjlmerhqimvtagkpscmpeec6j4vymrcm2jshl3upifl7mda | ociconnect | ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq | VNPA-Exec-Policy description | allow any-user to inspect compartments in tenancy where all { request.principal.type = 'vnpa-service' } \| allow any-user to read instances in tenancy where all { request.principal.type = 'vnpa-service' } \| allow any-user to read virtual-network-family in tenancy where all { request.principal.type = 'vnpa-service' } \| allow any-user to read load-balancers in tenancy where all { request.principal.type = 'vnpa-service' } \| allow any-user to read network-security-group in tenancy where all { request.principal.type = 'vnpa-service' } | 2026-09-13T14:29:22Z |
| St_practice1_policy | ocid1.policy.oc1..aaaaaaaa3455styolzlt5tbe3bjzo22wwsrue4ez5l2woghfdlgvf3kaz33q | St_practice1 | ocid1.compartment.oc1..aaaaaaaarlhlfy7qfa6qhlj6zk5wvrp7cqr2x2b6sythkzrogjfgjzm67feq | St_practice1_policy | Allow group St_practice1_group to manage all-resources in compartment St_practice1 where request.region = 'us-ashburn-1' \| Allow group St_practice1_group to manage compartments in compartment St_practice1 where request.region = 'us-ashburn-1' \| allow group St_practice1_group to use tag-namespaces in compartment St_practice1 where request.region = 'us-ashburn-1' | 2026-09-15T06:16:39Z |
| St_practice2_policy | ocid1.policy.oc1..aaaaaaaa72xosd65jht4kefws3o7fk77bwbs5f6l6l4rn54fjuh3cebwfhqa | St_practice2 | ocid1.compartment.oc1..aaaaaaaagnsrm7s5nuwtyglq6kmfvu5hbpcfsfrdreg7slufnm4oaepw6yda | This policy is established to allow st to manage policies in St_practice2 | Allow group St_practice2_group to manage all-resources in compartment St_practice2 \| Allow group St_practice2_group to manage compartments in compartment St_practice2 \| allow group St_practice2_group to use tag-namespaces in compartment St_practice2 | 2026-09-14T20:08:43Z |
| St_practice3_policy | ocid1.policy.oc1..aaaaaaaaurigla2ae6frc2axmv2giofgegic4lmfrmwoksh66tifyqmtmi2a | St_practice3 | ocid1.compartment.oc1..aaaaaaaavztyqbuupf4k7ujbof5khvklliexzwsr6tow63jstydryk4vqkfa | This policy is established to allow st to manage policies in St_practice3 | Allow group St_practice3_group to manage all-resources in compartment St_practice3 \| Allow group St_practice3_group to manage compartments in compartment St_practice3 \| allow group St_practice3_group to use tag-namespaces in compartment St_practice3 | 2026-09-14T20:24:50Z |
| St_practice5_policy | ocid1.policy.oc1..aaaaaaaaq6ekbzuknepykmid2crzsr4e4seqkpbhbxw6athjeq2ozpb6haka | St_practice5 | ocid1.compartment.oc1..aaaaaaaawxgf6rxio4fwjt53yedcsdxsuvt5ukqtxog7wv44wncy3fcati7a | St_practice5_policy | Allow group St_practice5_group to manage all-resources in compartment St_practice5 where request.region = 'us-ashburn-1' \| Allow group St_practice5_group to manage compartments in compartment St_practice5 where request.region = 'us-ashburn-1' \| allow group St_practice5_group to use tag-namespaces in compartment St_practice5 where request.region = 'us-ashburn-1' | 2026-09-15T06:19:40Z |



