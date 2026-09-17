# steps

**step 1:-** prompt

```txt
Write a complete, ready-to-run Python script using the official Oracle Cloud Infrastructure Python SDK (`oci`) to inspect and inventory all Virtual Cloud Networks (VCNs) under a specified parent compartment (including all nested/child compartments), export the structured metadata to a local CSV file with secured permissions (`0600`), and automatically upload that CSV file to an OCI Object Storage bucket.

### Environment & Authentication Context:
- Platform: OCI Code Editor / OCI Cloud Shell / Local Execution Environment.
- Authentication Strategy:
  - Implement dynamic fallback authentication:
    1. Primary: Local OCI configuration file (`oci.config.from_file()`).
    2. Fallback: Instance Principals (`oci.auth.signers.InstancePrincipalsSecurityTokenSigner()`).
- Configuration Variables (retrieved securely from environment variables):
  - `PARENT_COMPARTMENT_OCID`: Mandatory target parent compartment OCID.
  - `BUCKET_NAME`: Target OCI Object Storage bucket name where the CSV will be uploaded.
  - `OBJECT_STORAGE_NAMESPACE`: Object Storage Namespace (retrieved via environment variable or resolved dynamically via `get_namespace()`).
  - `OCI_VCN_CSV_NAME`: Local export filename (default: `oci_vcn_inventory.csv`).

### Code Style & Annotation Requirements:
- Every function, logical section, and API interaction MUST be thoroughly commented line-by-line or section-by-section.
- Include detailed inline comments explaining EXACTLY what each step does (e.g., recursive compartment tree traversal, SDK pagination handling, CIDR consolidation, POSIX permission enforcement `0600`, local CSV formatting, and direct `put_object()` API upload).

### Functional & Technical Requirements:

1. Recursive Compartment Discovery:
   - Target the parent compartment using `PARENT_COMPARTMENT_OCID`.
   - Recursively traverse all nested child compartments across all levels using `identity_client.list_compartments()`.
   - Build an in-memory mapping of `compartment_id` to `compartment_name` for accurate output labeling.

2. VCN Resource Metadata Extraction:
   Extract and structure the following attributes for every Virtual Cloud Network (VCN) found into specific CSV columns:
   - Placement & Identification: `compartment_name`, `compartment_id`
   - Network Metadata: `vcn_name`, `vcn_id`, `lifecycle_state`
   - Address Space: `cidr_blocks` (Consolidating primary `cidr_block` and secondary `cidr_blocks` into a unified comma-separated string)
   - DNS Configuration: `dns_label`, `vcn_domain_name`
   - Creation Details: `time_created` (Formatted in ISO-8601 UTC string format)

3. API Resiliency, Pagination & Exponential Backoff:
   - Implement an SDK wrapper (`sdk_call_with_retries`) with retry logic and exponential backoff to handle transient network glitches, service errors, or rate limits (`429` / `5xx`).
   - Use `oci.pagination.list_call_get_all_results` across all listing API endpoints (`list_compartments`, `list_vcns`) to guarantee complete data collection across deep hierarchies.
   - Wrap SDK calls in robust try-except error handling to catch and log permission denials (`403`) or missing entities (`404`) without crashing script execution.

4. Secured File Output & Direct Object Storage Upload:
   - Enforce POSIX file security by writing the local CSV file using low-level file descriptor flags (`os.O_WRONLY | os.O_CREAT | os.O_TRUNC`) with strict `0600` permissions (Owner Read/Write only).
   - Write all aggregated VCN inventory records locally using Python's `csv.DictWriter`.
   - Validate destination bucket availability using `object_storage_client.get_bucket()`.
   - Upload the generated file directly to OCI Object Storage using `object_storage_client.put_object()`.
   - Print clear terminal status logs confirming local file creation (with full absolute path) and successful Object Storage upload details (HTTP status, bucket name, namespace, and target object key).
```

**step 2:-**

```py
#!/usr/bin/env python3
"""
oci_vcn_inventory.py
Complete script to:
  - Discover all compartments under a parent compartment OCID
  - Enumerate all Virtual Cloud Networks (VCNs)
  - Extract compartment, CIDR, DNS domain, and creation metadata
  - Write output to a local CSV file with secured permissions (0600)
  - Check target Object Storage bucket existence and upload the output CSV
"""

import os
import csv
import sys
import traceback
import time
from typing import Dict, List

import oci
from oci import exceptions as oci_exceptions
from oci import pagination

# -----------------------------
# Configuration Variables
# -----------------------------
PARENT_COMPARTMENT_OCID = os.environ.get(
    "PARENT_COMPARTMENT_OCID", 
    "<REPLACE_WITH_APP_COMPARTMENT_OCID>"
)
BUCKET_NAME = os.environ.get("BUCKET_NAME", "<REPLACE_WITH_BUCKET_NAME>")
OBJECT_STORAGE_NAMESPACE = os.environ.get("OBJECT_STORAGE_NAMESPACE", "")
CSV_FILENAME = "<REPLACE_WITH_FILE_NAME_WITH_EXTENSION (.csv)>"

API_RETRY_DELAY = 2
API_MAX_RETRIES = 3


# -----------------------------
# Utility: Robust Call Wrapper
# -----------------------------
def sdk_call_with_retries(func, *args, **kwargs):
    """Wrapper to call OCI SDK functions with a transient error retry/backoff strategy."""
    last_exc = None
    for attempt in range(1, API_MAX_RETRIES + 1):
        try:
            return func(*args, **kwargs)
        except (oci_exceptions.ServiceError, oci_exceptions.RequestException, oci_exceptions.CompositeOperationError) as exc:
            last_exc = exc
            code = getattr(exc, 'status', None)
            if code == 429 or (isinstance(code, int) and 500 <= code < 600):
                time.sleep(API_RETRY_DELAY * attempt)
                continue
            raise
        except Exception as exc:
            last_exc = exc
            time.sleep(API_RETRY_DELAY * attempt)
            continue
    raise last_exc


# -----------------------------
# Client Creation (Dual Auth Support)
# -----------------------------
def create_clients() -> Dict[str, object]:
    """
    Create OCI clients using local ~/.oci/config profile first.
    Falls back to Instance Principals for OCI Cloud Shell or Compute VMs upon ConfigFileNotFoundError.
    """
    try:
        config = oci.config.from_file()
        if "key_file" in config:
            config["key_file"] = os.path.expanduser(config["key_file"])
            
        print("[AUTH] Successfully initialized OCI SDK using local profile configuration.")
        return {
            "identity": oci.identity.IdentityClient(config),
            "vcn": oci.core.VirtualNetworkClient(config),
            "object_storage": oci.object_storage.ObjectStorageClient(config),
        }

    except oci_exceptions.ConfigFileNotFound:
        print("[AUTH] Local config file not found. Falling back to Instance Principals.")
        try:
            signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
            config = {}
            return {
                "identity": oci.identity.IdentityClient(config, signer=signer),
                "vcn": oci.core.VirtualNetworkClient(config, signer=signer),
                "object_storage": oci.object_storage.ObjectStorageClient(config, signer=signer),
            }
        except Exception as e:
            print(f"[CRITICAL] Instance Principals initialization failed: {e}", file=sys.stderr)
            raise
    except Exception as exc:
        print(f"[CRITICAL] OCI Configuration validation failed: {exc}", file=sys.stderr)
        raise


# -----------------------------
# Recursive Compartment Discovery
# -----------------------------
def discover_compartments(identity_client, parent_compartment_id: str) -> Dict[str, str]:
    """Recursively traverse compartments under parent_compartment_id."""
    compartments = {}

    try:
        parent = sdk_call_with_retries(identity_client.get_compartment, parent_compartment_id)
        compartments[parent_compartment_id] = parent.data.name
    except Exception:
        compartments[parent_compartment_id] = parent_compartment_id

    stack = [parent_compartment_id]

    while stack:
        current = stack.pop()
        try:
            response = sdk_call_with_retries(
                pagination.list_call_get_all_results,
                identity_client.list_compartments,
                current,
                compartment_id_in_subtree=False,
                lifecycle_state="ACTIVE",
                access_level="ACCESSIBLE"
            )
            child_compartments = response.data
        except Exception as exc:
            print(f"[WARN] Failed to list child compartments under {current}: {exc}", file=sys.stderr)
            continue

        for comp in child_compartments:
            compartments[comp.id] = comp.name
            stack.append(comp.id)

    return compartments


# -----------------------------
# VCN Data Collection
# -----------------------------
def collect_vcn_inventory(vcn_client, compartments_map: Dict[str, str]) -> List[Dict]:
    """Collect Virtual Cloud Networks (VCNs) across all discoverable compartments."""
    inventory = []

    for comp_ocid, comp_name in compartments_map.items():
        try:
            vcns_resp = sdk_call_with_retries(
                pagination.list_call_get_all_results,
                vcn_client.list_vcns,
                comp_ocid
            )
            vcns = vcns_resp.data
        except Exception as exc:
            print(f"[WARN] Failed listing VCNs in compartment {comp_name} ({comp_ocid}): {exc}", file=sys.stderr)
            continue

        for vcn in vcns:
            # Consolidate CIDR blocks (primary and secondary)
            cidr_blocks_list = []
            if getattr(vcn, "cidr_block", None):
                cidr_blocks_list.append(vcn.cidr_block)
            if getattr(vcn, "cidr_blocks", None):
                for cb in vcn.cidr_blocks:
                    if cb not in cidr_blocks_list:
                        cidr_blocks_list.append(cb)

            cidr_str = ", ".join(cidr_blocks_list) if cidr_blocks_list else "N/A"

            inventory.append({
                "compartment_name": comp_name,
                "compartment_id": comp_ocid,
                "vcn_name": getattr(vcn, "display_name", ""),
                "vcn_id": vcn.id,
                "cidr_blocks": cidr_str,
                "dns_label": getattr(vcn, "dns_label", "N/A"),
                "vcn_domain_name": getattr(vcn, "vcn_domain_name", "N/A"),
                "time_created": vcn.time_created.isoformat() if getattr(vcn, "time_created", None) else "N/A"
            })

    return inventory


# -----------------------------
# Secure CSV Writing Utility
# -----------------------------
def write_inventory_to_csv_secure(inventory: List[Dict], filename: str):
    """
    Writes VCN output to a restricted file handle enforcing POSIX 0600 permissions.
    """
    headers = [
        "compartment_name",
        "compartment_id",
        "vcn_name",
        "vcn_id",
        "cidr_blocks",
        "dns_label",
        "vcn_domain_name",
        "time_created"
    ]

    flags = os.O_WRONLY | os.O_CREAT | os.O_TRUNC
    mode = 0o600  # Owner Read/Write only

    file_descriptor = os.open(filename, flags, mode)
    with open(file_descriptor, mode="w", newline="", encoding="utf-8") as csvfile:
        writer = csv.DictWriter(csvfile, fieldnames=headers)
        writer.writeheader()
        for rec in inventory:
            row = {h: rec.get(h, "") for h in headers}
            writer.writerow(row)


# -----------------------------
# Object Storage Check & Upload
# -----------------------------
def check_bucket_exists(object_storage_client, namespace_name: str, bucket_name: str) -> bool:
    """Check existence and access permissions to target Object Storage bucket."""
    try:
        object_storage_client.get_bucket(namespace_name, bucket_name)
        return True
    except oci_exceptions.ServiceError as exc:
        if exc.status in (404, 403):
            return False
        raise
    except Exception:
        return False


def upload_file_to_object_storage(object_storage_client, namespace_name: str, bucket_name: str, object_name: str, local_file_path: str):
    """Streams local CSV file directly to target Object Storage bucket."""
    with open(local_file_path, "rb") as f:
        return sdk_call_with_retries(
            object_storage_client.put_object,
            namespace_name,
            bucket_name,
            object_name,
            put_object_body=f
        )


# -----------------------------
# Main Execution Entrypoint
# -----------------------------
def main():
    print("=" * 70)
    print("           OCI VCN RESOURCES SECURE INVENTORY SYSTEM           ")
    print("=" * 70)

    if not PARENT_COMPARTMENT_OCID:
        print("[CRITICAL ERROR] Mandatory 'PARENT_COMPARTMENT_OCID' environment variable is missing.", file=sys.stderr)
        sys.exit(1)

    try:
        # 1) Initialize Clients
        clients = create_clients()

        # 2) Discover Compartments
        print(f"\n[DISCOVERY] Traversing compartment scope under parent OCID:\n            -> {PARENT_COMPARTMENT_OCID}")
        compartments_map = discover_compartments(clients["identity"], PARENT_COMPARTMENT_OCID)
        print(f"[DISCOVERY] Found {len(compartments_map)} active compartment(s).")

        # 3) Collect VCN Inventory Data
        print("\n[COLLECT] Traversing Virtual Network Client for VCNs...")
        inventory = collect_vcn_inventory(clients["vcn"], compartments_map)
        print(f"[COLLECT] Inventory successfully generated for {len(inventory)} total VCN(s).")

        # 4) Write Local CSV File (Enforcing 0600 permissions)
        print(f"\n[FILE] Persisting output to secured local file: '{CSV_FILENAME}'")
        write_inventory_to_csv_secure(inventory, CSV_FILENAME)
        abs_path = os.path.abspath(CSV_FILENAME)
        print(f"[FILE] Secured local file created (0600 permissions) at:\n       -> {abs_path}")

        # 5) Object Storage Check & Cloud Upload
        print("\n[STORAGE] Assessing Object Storage upload parameters...")
        if not BUCKET_NAME:
            print("[STORAGE] Environment variable 'BUCKET_NAME' omitted. Skipping cloud upload.")
        else:
            namespace = OBJECT_STORAGE_NAMESPACE
            if not namespace:
                try:
                    ns_resp = sdk_call_with_retries(clients["object_storage"].get_namespace)
                    namespace = ns_resp.data
                except Exception as exc:
                    print(f"[WARN] Could not retrieve tenant namespace: {exc}", file=sys.stderr)
                    namespace = None

            if namespace:
                print(f"[STORAGE] Checking availability of bucket '{BUCKET_NAME}' in namespace '{namespace}'...")
                if check_bucket_exists(clients["object_storage"], namespace, BUCKET_NAME):
                    print(f"[STORAGE] Target bucket available. Commencing upload...")
                    put_resp = upload_file_to_object_storage(
                        clients["object_storage"],
                        namespace,
                        BUCKET_NAME,
                        CSV_FILENAME,
                        CSV_FILENAME
                    )
                    status = getattr(put_resp, "status", "200")
                    print(f"[SUCCESS] Remote Sync Completed (HTTP Status: {status}).")
                    print(f"          Destination Path: {namespace}/{BUCKET_NAME}/{CSV_FILENAME}")
                else:
                    print(f"[WARN] Bucket '{BUCKET_NAME}' missing or permission denied. Skipping remote upload.")

        print("\n" + "=" * 70)
        print("VCN INVENTORY PROCESS COMPLETED SUCCESSFULLY")
        print("=" * 70)

    except Exception as e:
        print("\n[FATAL ERROR] Execution halted due to unhandled condition:", file=sys.stderr)
        traceback.print_exc()
        sys.exit(2)


if __name__ == "__main__":
    main()
```



**step 3:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8434d944-dc98-4146-a26e-d6de4f4938ab" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f4be0651-dce6-4821-8e1f-6a8687faa844" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ea311aac-2ca7-4ec9-8238-e148afa8b54a" />




**step 4:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0566d702-4a07-4e53-9d40-a36f06106e2f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8044cc7f-be8d-4dec-998a-a5df95aee3f7" />


| compartment_name | compartment_id | vcn_name | vcn_id | cidr_blocks | dns_label | vcn_domain_name | time_created |
|---|---|---|---|---|---|---|---|
| flipkart_dev_spoke1_network_cmp | ocid1.compartment.oc1..aaaaaaaa4gx2a5hf34oai7t2o2p5eijh7ickugwcr3s3jdpmfpsast3znbna | flipkart_dev_spoke1_vcn | ocid1.vcn.oc1.iad.amaaaaaah2vcsdqaakfnzkozcehu4rns4m5lcmr7g6j7ywhsou5ngusep3eq | 10.0.1.0/24 | devspoke1vcn | devspoke1vcn.oraclevcn.com | 2026-09-15T12:09:02.260000+00:00 |
| flipkart_dev_hub_network_cmp | ocid1.compartment.oc1..aaaaaaaau7kppavevi4lfx45omclrpznljaeowirdfu43564dwjn5sppuxuq | flipkart_dev_hub_vcn | ocid1.vcn.oc1.iad.amaaaaaah2vcsdqafhlln7lejuiqvrc5uk2o4sl5vvgzkz4cmsehs4fy7rna | 10.0.0.0/24 | | | 2026-09-15T12:09:01.831000+00:00 |







