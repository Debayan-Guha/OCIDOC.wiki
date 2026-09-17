# steps

**step 1:-** prompt

```txt
Write a complete, ready-to-run Python script using the official Oracle Cloud Infrastructure Python SDK (`oci`) to inspect and inventory all Compute VM instances under a specified parent compartment (including all nested/child compartments), export the structured metadata to a local CSV file, and automatically upload that CSV file to an OCI Object Storage bucket.

### Environment & Authentication Context:
- Platform: OCI Code Editor / OCI Cloud Shell / Local Execution Environment.
- Authentication Strategy:
  - Implement dynamic fallback authentication:
    1. Primary: Local OCI configuration file (`oci.config.from_file()`).
    2. Fallback: Instance Principals (`oci.auth.signers.InstancePrincipalsSecurityTokenSigner()`) or Cloud Shell Delegation Token (`oci.auth.signers.get_composite_signer_with_resource_principal()`).
- Configuration Variables:
  - `PARENT_COMPARTMENT_OCID`: Target parent compartment OCID.
  - `BUCKET_NAME`: Target OCI Object Storage bucket name where the CSV will be uploaded.
  - `OBJECT_STORAGE_NAMESPACE`: (Optional) Object Storage Namespace (or retrieved dynamically via `get_namespace()`).
  - `CSV_FILENAME`: Local export filename (default: `oci_app_vms_inventory.csv`).

### Code Style & Annotation Requirements:
- Every function, logical section, and API interaction MUST be thoroughly commented line-by-line or section-by-section.
- Include detailed inline comments explaining EXACTLY what each step does (e.g., recursive compartment tree traversal, SDK pagination handling, VNIC/IP resolution, volume lookup, local CSV formatting, and direct `put_object()` API upload).

### Functional & Technical Requirements:

1. Recursive Compartment Discovery:
   - Target the parent compartment using `PARENT_COMPARTMENT_OCID`.
   - Recursively traverse all nested child compartments across all levels using `identity_client.list_compartments()`.
   - Build an in-memory mapping of `compartment_id` to `compartment_name` for accurate output labeling.

2. Instance & Resource Metadata Extraction:
   Extract and structure the following attributes for every VM instance found into specific CSV columns:
   - Placement & Location: `availability_domain`, `compartment_name`, `compartment_id`
   - Instance Details: `instance_name`, `instance_id`, `lifecycle_state`
   - Hardware Specs: `shape`, `ocpus`, `memory_gb` (Look up shape specs via `list_shapes()` with caching)
   - Boot Volume Specs: `boot_volume_name`, `boot_volume_id`, `boot_volume_size_gb`
   - Attached Block Volumes: `block_volume_name`, `block_volume_id`, `block_volume_size_gb` (Comma-separated string for multiple attachments)
   - Network & VCN Specs: `vcn_name`, `vcn_id`, `subnet_name`, `subnet_id`
   - IP Addressing: `private_ip`, `public_ip` (Resolved via primary VNIC mapping)

3. API Resiliency & Pagination:
   - Use `oci.pagination.list_call_get_all_results` across all listing API endpoints to guarantee complete data collection.
   - Wrap SDK calls in robust try-except error handling to handle permission denials, missing entities, or API rate limiting (`429`).

4. File Output & Direct Object Storage Upload:
   - Write all aggregated inventory records locally to `oci_app_vms_inventory.csv` using Python's `csv.DictWriter`.
   - Validate destination bucket existence using `object_storage_client.get_bucket()`.
   - Upload the generated file using `object_storage_client.put_object()`.
   - Print clear terminal status logs confirming local file creation and successful Object Storage upload details (bucket name, namespace, and object key).
```

**step 2:-**

```py
#!/usr/bin/env python3
# oci_app_vms_inventory.py
# Complete, ready-to-run script to:
#   - discover all compartments under a parent compartment OCID
#   - enumerate all Compute VM instances in those compartments
#   - gather instance, boot volume, block volume, and network metadata
#   - write the inventory to a local CSV file named `oci_app_vms_inventory.csv`
#   - check if the target Object Storage bucket exists:
#       * Uploads CSV if bucket exists
#       * Retains local CSV and logs warning if bucket is missing/unreachable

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
# Configuration variables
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
# Utility: Robust call wrapper
# -----------------------------
def sdk_call_with_retries(func, *args, **kwargs):
    """Wrapper to call OCI SDK functions with a simple retry/backoff strategy."""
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
# Client creation (Dual Auth support)
# -----------------------------
def create_clients():
    """
    Create OCI clients using local ~/.oci/config profile if available.
    Falls back to Instance Principals for OCI Cloud Shell or Compute VMs.
    """
    try:
        config = oci.config.from_file()  # Loads DEFAULT profile
        
        if "key_file" in config:
            config["key_file"] = os.path.expanduser(config["key_file"])
            
        print("[AUTH] Successfully initialized OCI SDK using local ~/.oci/config profile.")
        
        return {
            "identity": oci.identity.IdentityClient(config),
            "compute": oci.core.ComputeClient(config),
            "blockstorage": oci.core.BlockstorageClient(config),
            "vcn": oci.core.VirtualNetworkClient(config),
            "object_storage": oci.object_storage.ObjectStorageClient(config),
        }

    except Exception as e:
        print(f"[AUTH] Config file fallback triggered ({e}). Using Instance Principals.")
        signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
        config = {}

        return {
            "identity": oci.identity.IdentityClient(config, signer=signer),
            "compute": oci.core.ComputeClient(config, signer=signer),
            "blockstorage": oci.core.BlockstorageClient(config, signer=signer),
            "vcn": oci.core.VirtualNetworkClient(config, signer=signer),
            "object_storage": oci.object_storage.ObjectStorageClient(config, signer=signer),
        }


# -----------------------------
# Recursive compartment discovery
# -----------------------------
def discover_compartments(identity_client, parent_compartment_id) -> Dict[str, str]:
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
# Helpers: Resource lookups & caches
# -----------------------------
def get_shape_info_for_instance(compute_client, compartment_cache_shapes, compartment_id, shape_name):
    """Retrieve shape metadata (OCPU and memory) with caching."""
    cache_key = compartment_id
    if cache_key not in compartment_cache_shapes:
        try:
            shapes_resp = sdk_call_with_retries(pagination.list_call_get_all_results, compute_client.list_shapes, compartment_id)
            shapes = shapes_resp.data
            shape_map = {s.shape: s for s in shapes}
            compartment_cache_shapes[cache_key] = shape_map
        except Exception:
            compartment_cache_shapes[cache_key] = {}

    shape_map = compartment_cache_shapes.get(cache_key, {})
    shape_obj = shape_map.get(shape_name)
    if not shape_obj:
        for cmap in compartment_cache_shapes.values():
            if shape_name in cmap:
                shape_obj = cmap[shape_name]
                break

    if shape_obj:
        ocpus = getattr(shape_obj, "ocpus", None)
        memory = getattr(shape_obj, "memory_in_gbs", None)
        return ocpus, memory
    return None, None


# -----------------------------
# Main traversal: Instances & metadata collection
# -----------------------------
def collect_instances_inventory(clients: Dict[str, object], compartments_map: Dict[str, str]) -> List[Dict]:
    """Collect instance metadata across all compartments."""
    compute_client = clients["compute"]
    blockstorage_client = clients["blockstorage"]
    vcn_client = clients["vcn"]

    subnet_cache = {}
    vcn_cache = {}
    shapes_cache = {}

    inventory = []

    for comp_ocid, comp_name in compartments_map.items():
        try:
            instances_resp = sdk_call_with_retries(pagination.list_call_get_all_results, compute_client.list_instances, comp_ocid)
            instances = instances_resp.data
        except Exception as exc:
            print(f"[WARN] Failed to list instances in compartment {comp_ocid} ({comp_name}): {exc}", file=sys.stderr)
            continue

        for inst in instances:
            inst_id = inst.id
            inst_name = inst.display_name
            lifecycle = inst.lifecycle_state
            availability_domain = getattr(inst, "availability_domain", None)
            shape_name = getattr(inst, "shape", None)
            compartment_id = inst.compartment_id
            compartment_name = compartments_map.get(compartment_id, comp_name)

            ocpus, memory_gb = get_shape_info_for_instance(compute_client, shapes_cache, compartment_id, shape_name)

            # Boot volumes
            boot_volumes_info = []
            try:
                boot_attach_resp = sdk_call_with_retries(
                    pagination.list_call_get_all_results, 
                    compute_client.list_boot_volume_attachments, 
                    availability_domain=availability_domain,
                    compartment_id=compartment_id, 
                    instance_id=inst_id
                )
                for bva in boot_attach_resp.data:
                    boot_vol_id = getattr(bva, "boot_volume_id", None)
                    if boot_vol_id:
                        try:
                            boot_vol = sdk_call_with_retries(blockstorage_client.get_boot_volume, boot_vol_id)
                            bv = boot_vol.data
                            boot_volumes_info.append({
                                "boot_volume_id": boot_vol_id,
                                "boot_volume_name": getattr(bv, "display_name", ""),
                                "boot_volume_size_gb": str(getattr(bv, "size_in_gbs", ""))
                            })
                        except Exception as e:
                            boot_volumes_info.append({
                                "boot_volume_id": boot_vol_id,
                                "boot_volume_name": "",
                                "boot_volume_size_gb": "",
                                "error": str(e)
                            })
            except Exception as exc:
                print(f"[WARN] Could not list boot volume attachments for instance {inst_id}: {exc}", file=sys.stderr)

            # Block volumes
            block_volumes_info = []
            try:
                vol_attach_resp = sdk_call_with_retries(
                    pagination.list_call_get_all_results, 
                    compute_client.list_volume_attachments, 
                    compartment_id, 
                    instance_id=inst_id
                )
                for va in vol_attach_resp.data:
                    vol_id = getattr(va, "volume_id", None)
                    if vol_id:
                        try:
                            vol = sdk_call_with_retries(blockstorage_client.get_volume, vol_id)
                            v = vol.data
                            block_volumes_info.append({
                                "volume_id": vol_id,
                                "volume_name": getattr(v, "display_name", ""),
                                "volume_size_gb": str(getattr(v, "size_in_gbs", ""))
                            })
                        except Exception as e:
                            block_volumes_info.append({
                                "volume_id": vol_id,
                                "volume_name": "",
                                "volume_size_gb": "",
                                "error": str(e)
                            })
            except Exception as exc:
                print(f"[WARN] Could not list block volume attachments for instance {inst_id}: {exc}", file=sys.stderr)

            # Network
            primary_vnic = None
            vnic_attachments = []
            try:
                vnic_attach_resp = sdk_call_with_retries(
                    pagination.list_call_get_all_results, 
                    compute_client.list_vnic_attachments, 
                    compartment_id, 
                    instance_id=inst_id
                )
                vnic_attachments = vnic_attach_resp.data
            except Exception as exc:
                print(f"[WARN] Could not list VNIC attachments for instance {inst_id}: {exc}", file=sys.stderr)

            for vna in vnic_attachments:
                if getattr(vna, "is_primary", False):
                    primary_vnic = vna
                    break
            if not primary_vnic and len(vnic_attachments) > 0:
                primary_vnic = vnic_attachments[0]

            subnet_name = None
            subnet_id = None
            vcn_name = None
            vcn_id = None
            private_ip = None
            public_ips = []

            if primary_vnic:
                vnic_id = getattr(primary_vnic, "vnic_id", None)
                vnic_obj = None
                try:
                    vnic_resp = sdk_call_with_retries(vcn_client.get_vnic, vnic_id)
                    vnic_obj = vnic_resp.data
                    private_ip = getattr(vnic_obj, "private_ip", None)
                    subnet_id = getattr(vnic_obj, "subnet_id", None)
                    
                    if getattr(vnic_obj, "public_ip", None):
                        public_ips.append(vnic_obj.public_ip)
                except Exception as exc:
                    print(f"[WARN] Could not get VNIC {vnic_id} for instance {inst_id}: {exc}", file=sys.stderr)

                if subnet_id:
                    if subnet_id in subnet_cache:
                        subnet = subnet_cache[subnet_id]
                    else:
                        try:
                            subnet = sdk_call_with_retries(vcn_client.get_subnet, subnet_id).data
                            subnet_cache[subnet_id] = subnet
                        except Exception as exc:
                            subnet = None
                            print(f"[WARN] Could not get subnet {subnet_id}: {exc}", file=sys.stderr)

                    if subnet:
                        subnet_name = getattr(subnet, "display_name", None)
                        vcn_id = getattr(subnet, "vcn_id", None)
                        if vcn_id:
                            if vcn_id in vcn_cache:
                                vcn = vcn_cache[vcn_id]
                            else:
                                try:
                                    vcn = sdk_call_with_retries(vcn_client.get_vcn, vcn_id).data
                                    vcn_cache[vcn_id] = vcn
                                except Exception as exc:
                                    vcn = None
                                    print(f"[WARN] Could not get VCN {vcn_id}: {exc}", file=sys.stderr)
                            if vcn:
                                vcn_name = getattr(vcn, "display_name", None)

                # Public IPs query
                try:
                    pub_resp = sdk_call_with_retries(
                        pagination.list_call_get_all_results, 
                        vcn_client.list_public_ips, 
                        scope="REGION",
                        compartment_id=compartment_id, 
                        assigned_entity_id=vnic_id
                    )
                    for p in pub_resp.data:
                        ip_addr = getattr(p, "ip_address", None)
                        if ip_addr and ip_addr not in public_ips:
                            public_ips.append(ip_addr)
                except Exception as exc:
                    print(f"[WARN] Could not list public IPs for VNIC {vnic_id}: {exc}", file=sys.stderr)

            # Flatten volume data into comma-separated strings for split columns
            boot_vol_names = ", ".join([bv["boot_volume_name"] for bv in boot_volumes_info if bv.get("boot_volume_name")])
            boot_vol_ids = ", ".join([bv["boot_volume_id"] for bv in boot_volumes_info if bv.get("boot_volume_id")])
            boot_vol_sizes = ", ".join([bv["boot_volume_size_gb"] for bv in boot_volumes_info if bv.get("boot_volume_size_gb")])

            block_vol_names = ", ".join([bv["volume_name"] for bv in block_volumes_info if bv.get("volume_name")])
            block_vol_ids = ", ".join([bv["volume_id"] for bv in block_volumes_info if bv.get("volume_id")])
            block_vol_sizes = ", ".join([bv["volume_size_gb"] for bv in block_volumes_info if bv.get("volume_size_gb")])

            public_ip_str = ", ".join([ip for ip in public_ips if ip]) if public_ips else ""

            record = {
                "availability_domain": availability_domain,
                "compartment_name": compartment_name,
                "compartment_id": compartment_id,
                "instance_name": inst_name,
                "instance_id": inst_id,
                "lifecycle_state": lifecycle,
                "shape": shape_name,
                "ocpus": ocpus,
                "memory_gb": memory_gb,
                "boot_volume_name": boot_vol_names,
                "boot_volume_id": boot_vol_ids,
                "boot_volume_size_gb": boot_vol_sizes,
                "block_volume_name": block_vol_names,
                "block_volume_id": block_vol_ids,
                "block_volume_size_gb": block_vol_sizes,
                "vcn_name": vcn_name,
                "vcn_id": vcn_id,
                "subnet_name": subnet_name,
                "subnet_id": subnet_id,
                "private_ip": private_ip,
                "public_ip": public_ip_str
            }

            inventory.append(record)

    return inventory


# -----------------------------
# CSV writing utility
# -----------------------------
def write_inventory_to_csv(inventory: List[Dict], filename: str):
    """Write the inventory list of dicts to a CSV file."""
    headers = [
        "availability_domain", "compartment_name", "compartment_id", "instance_name", "instance_id",
        "lifecycle_state", "shape", "ocpus", "memory_gb", 
        "boot_volume_name", "boot_volume_id", "boot_volume_size_gb",
        "block_volume_name", "block_volume_id", "block_volume_size_gb",
        "vcn_name", "vcn_id", "subnet_name", "subnet_id", "private_ip", "public_ip"
    ]

    with open(filename, "w", newline="", encoding="utf-8") as csvfile:
        writer = csv.DictWriter(csvfile, fieldnames=headers)
        writer.writeheader()
        for rec in inventory:
            row = {h: rec.get(h, "") for h in headers}
            writer.writerow(row)


# -----------------------------
# Object Storage existence check & upload
# -----------------------------
def check_bucket_exists(object_storage_client, namespace_name, bucket_name) -> bool:
    """Check if the bucket exists and is accessible."""
    try:
        object_storage_client.get_bucket(namespace_name, bucket_name)
        return True
    except oci_exceptions.ServiceError as exc:
        if exc.status in (404, 403):
            return False
        raise
    except Exception:
        return False


def upload_file_to_object_storage(object_storage_client, namespace_name, bucket_name, object_name, local_file_path):
    """Stream local file to Object Storage using put_object."""
    with open(local_file_path, "rb") as f:
        return sdk_call_with_retries(
            object_storage_client.put_object,
            namespace_name,
            bucket_name,
            object_name,
            put_object_body=f
        )


# -----------------------------
# Main execution
# -----------------------------
def main():
    """Main program orchestration."""
    print("=" * 70)
    print("               OCI APP VMs INVENTORY SYSTEM              ")
    print("=" * 70)

    if not PARENT_COMPARTMENT_OCID:
        print("[ERROR] PARENT_COMPARTMENT_OCID is not set properly.", file=sys.stderr)
        sys.exit(1)

    try:
        # 1) Create OCI SDK Clients
        clients = create_clients()

        # 2) Discover Compartments
        print(f"\n[DISCOVERY] Scanning compartments under parent OCID:\n            -> {PARENT_COMPARTMENT_OCID}")
        compartments_map = discover_compartments(clients["identity"], PARENT_COMPARTMENT_OCID)
        print(f"[DISCOVERY] Found {len(compartments_map)} active compartment(s).")

        # 3) Collect Inventory Data
        print("\n[COLLECT] Traversing compute instances and network metadata...")
        inventory = collect_instances_inventory(clients, compartments_map)
        print(f"[COLLECT] Inventory successfully generated for {len(inventory)} VM instance(s).")

        # 4) Save to local CSV File
        print(f"\n[FILE] Writing output data to local file: '{CSV_FILENAME}'")
        write_inventory_to_csv(inventory, CSV_FILENAME)
        abs_path = os.path.abspath(CSV_FILENAME)
        print(f"[FILE] Local file created successfully at:\n       -> {abs_path}")

        # 5) Check bucket existence & Upload
        print("\n[STORAGE] Preparing Object Storage upload step...")

        if not BUCKET_NAME or "<REPLACE_WITH_BUCKET_NAME>" in BUCKET_NAME:
            print("[STORAGE] Bucket name is unconfigured or skipped. Keeping local CSV file only.")
        else:
            namespace = OBJECT_STORAGE_NAMESPACE.strip()
            if not namespace:
                try:
                    ns_resp = sdk_call_with_retries(clients["object_storage"].get_namespace)
                    namespace = ns_resp.data
                except Exception as exc:
                    print(f"[WARN] Could not retrieve Object Storage namespace: {exc}", file=sys.stderr)
                    namespace = None

            if namespace:
                print(f"[STORAGE] Checking presence of bucket '{BUCKET_NAME}' in namespace '{namespace}'...")
                bucket_present = check_bucket_exists(clients["object_storage"], namespace, BUCKET_NAME)

                if bucket_present:
                    print(f"[STORAGE] Bucket '{BUCKET_NAME}' found. Uploading '{CSV_FILENAME}'...")
                    put_resp = upload_file_to_object_storage(
                        clients["object_storage"],
                        namespace,
                        BUCKET_NAME,
                        CSV_FILENAME,
                        CSV_FILENAME
                    )
                    status = getattr(put_resp, "status", "200")
                    print(f"[SUCCESS] Upload completed (HTTP Status: {status}).")
                    print(f"          Path: {namespace}/{BUCKET_NAME}/{CSV_FILENAME}")
                else:
                    print(f"[WARN] Bucket '{BUCKET_NAME}' does NOT exist or is not accessible.")
                    print("[STORAGE] Skipping cloud upload. Local CSV file remains intact and ready for use.")

        print("\n" + "=" * 70)
        print("PROCESS COMPLETED SUCCESSFULLY")
        print("=" * 70)

    except Exception as e:
        print("\n[FATAL ERROR] An unexpected error occurred during execution:", file=sys.stderr)
        traceback.print_exc()
        sys.exit(2)


if __name__ == "__main__":
    main()
```




**step 3:-** setting up the oci config file

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1c77750f-1f9f-4dab-a08f-21133f14885c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cad258b4-143e-4dd2-a365-333e9d133c14" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f990c986-a035-495e-a6de-869a8fe96678" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8847455c-c5f6-447f-b06f-a17ef8eeab32" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/505f12ef-487f-471b-9a23-9ffc0ef8b6e3" />



**step 4:-** 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4c2b3b79-9b74-4dd3-8f94-658247ee9835" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6feddf49-e648-4135-a791-c348ff22b280" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/282ed927-3ef7-4c5c-a206-848b3384b734" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f2f1cb93-42d2-4d81-8b1e-42511f68112c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f5ce2203-c91b-44bd-b153-066c007c101f" />




**step 5:-** 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/44362d0e-5744-4ac2-959c-ebead0e649d6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/55f95927-e520-4940-bea3-2b4f9f9b612e" />


**step 6:-** 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f65160a6-b68a-47c2-b999-366b02bb537c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fa8ea9d8-bf4d-4ab8-a2d3-9d601b04ebec" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7c37d70b-3fc8-4f1c-8c46-0bdd74605652" />




| availability_domain | compartment_name | compartment_id | instance_name | instance_id | lifecycle_state | shape | ocpus | memory_gb | boot_volume_name | boot_volume_id | boot_volume_size_gb | block_volume_name | block_volume_id | block_volume_size_gb | vcn_name | vcn_id | subnet_name | subnet_id | private_ip | public_ip |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| bVUk:US-ASHBURN-AD-1 | flipkart_dev_spoke1_compute_and_storage_cmp | ocid1.compartment.oc1..aaaaaaaaxvdea4ksdx4ylw36nt4xnglfy3bwjvjayr45cg7ah723hnlwlmla | flipkart_dev_spoke1_app_vm | ocid1.instance.oc1.iad.anuwcljth2vcsdqchde6rog537izjglbkenh2fw5unxc7mnjg4366cyjgzsq | STOPPED | VM.Standard.E5.Flex | 1.0 | 12.0 | flipkart_dev_spoke1_app_vm (Boot Volume) | ocid1.bootvolume.oc1.iad.abuwcljto7eiwogmprdqivaemlzsdkiesifjj4ty4edy7ptdkt7uss7ujgua | 70 | flipkart_dev_spoke1_app_vm_volume | ocid1.volume.oc1.iad.abuwcljtbswvdmufjddu3cza6bhmf2vpkzehthy6mjdkrwafcqde5htzpbta | 50 | flipkart_dev_spoke1_vcn | ocid1.vcn.oc1.iad.amaaaaaah2vcsdqaakfnzkozcehu4rns4m5lcmr7g6j7ywhsou5ngusep3eq | flipkart_dev_spoke1_vcn_app_private_subnet | ocid1.subnet.oc1.iad.aaaaaaaa3q7lqg2urwlm5qfkzjsf2oginslpojcyqyndjbopgvzx2ubulbpq | 10.0.1.83 | |
| bVUk:US-ASHBURN-AD-1 | flipkart_dev_spoke1_compute_and_storage_cmp | ocid1.compartment.oc1..aaaaaaaaxvdea4ksdx4ylw36nt4xnglfy3bwjvjayr45cg7ah723hnlwlmla | flipkart_dev_spoke1_web_vm | ocid1.instance.oc1.iad.anuwcljth2vcsdqcxvgognz2vl2utgfnnx6pfb3mxvfqwafalltcqybuuwqq | STOPPED | VM.Standard.E5.Flex | 1.0 | 12.0 | flipkart_dev_spoke1_web_vm (Boot Volume) | ocid1.bootvolume.oc1.iad.abuwcljt4wclwrqdktc7xlxwbbdavhp6qmxlsamxqztamwwdddnl43pmvuzq | 70 | | | | flipkart_dev_spoke1_vcn | ocid1.vcn.oc1.iad.amaaaaaah2vcsdqaakfnzkozcehu4rns4m5lcmr7g6j7ywhsou5ngusep3eq | flipkart_dev_spoke1_vcn_web_public_subnet | ocid1.subnet.oc1.iad.aaaaaaaanr5mlvcels73fkrm7tfzybjmbsw7misi4cvqtpxxht24p63bie7a | 10.0.1.4 | 150.136.140.169 |
| bVUk:US-ASHBURN-AD-1 | flipkart_dev_hub_compute_and_storage_cmp | ocid1.compartment.oc1..aaaaaaaa2o6qsb43o37cj4nxqkax7dkjbql7rt6eti2vhoirwfe4etrgdgea | flipkart_dev_hub_vm | ocid1.instance.oc1.iad.anuwcljth2vcsdqcilqqgcemx67sqwokxzu3jdcfcd2jhddp3qszmnoglwaq | STOPPED | VM.Standard.E5.Flex | 1.0 | 12.0 | flipkart_dev_hub_vm (Boot Volume) | ocid1.bootvolume.oc1.iad.abuwcljtmjfzajhvn4n7af775hqrj2rgtw4rmtau2ggi6clrhk6jftu2kd7q | 70 | | | | flipkart_dev_hub_vcn | ocid1.vcn.oc1.iad.amaaaaaah2vcsdqafhlln7lejuiqvrc5uk2o4sl5vvgzkz4cmsehs4fy7rna | flipkart_dev_hub_public_subnet | ocid1.subnet.oc1.iad.aaaaaaaa4f6ewm7wutucfju7p3t5kkpxx37dbfiuzedmwxx37to33lp3gnrq | 10.0.0.13 | 150.136.152.245 |



