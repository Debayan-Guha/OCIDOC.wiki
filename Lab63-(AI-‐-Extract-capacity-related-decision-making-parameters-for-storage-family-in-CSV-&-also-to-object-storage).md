# steps

**step 1:-** prompt

```txt
Write a complete, ready-to-run Python script using the official Oracle Cloud Infrastructure Python SDK (`oci`) to inspect and inventory ALL storage resources—including Block Volumes, Boot Volumes, and Object Storage Buckets—under a specified parent compartment (including all nested/child compartments), export the structured metadata to a local CSV file, and automatically upload that CSV file to a target OCI Object Storage bucket.

### Environment & Authentication Context:
- Platform: OCI Code Editor / OCI Cloud Shell / Local Execution Environment.
- Authentication Strategy:
  - Implement dynamic fallback authentication:
    1. Primary: Local OCI configuration file (`oci.config.from_file()`).
    2. Fallback: Instance Principals (`oci.auth.signers.InstancePrincipalsSecurityTokenSigner()`) or Cloud Shell Delegation Token (`oci.auth.signers.get_composite_signer_with_resource_principal()`).
- Configuration Variables:
  - `PARENT_COMPARTMENT_OCID`: Target parent compartment OCID.
  - `BUCKET_NAME`: Target OCI Object Storage bucket name where the inventory CSV will be stored.
  - `OBJECT_STORAGE_NAMESPACE`: (Optional) Object Storage Namespace (or retrieved dynamically via `get_namespace()`).
  - `CSV_FILENAME`: Local export filename (default: `oci_all_storage_inventory.csv`).

### Code Style & Annotation Requirements:
- Every function, logical section, and API interaction MUST be thoroughly commented line-by-line or section-by-section.
- Include detailed inline comments explaining EXACTLY what each step does (e.g., recursive compartment tree traversal, SDK pagination handling, storage type classification, volume attachment lookups, local CSV formatting, and direct `put_object()` API upload).

### Functional & Technical Requirements:

1. Recursive Compartment Discovery:
   - Target the parent compartment using `PARENT_COMPARTMENT_OCID`.
   - Recursively traverse all nested child compartments across all levels using `identity_client.list_compartments()`.
   - Build an in-memory mapping of `compartment_id` to `compartment_name` for accurate output labeling.

2. Comprehensive Storage Extraction & Classification:
   Extract and aggregate metadata across three distinct OCI storage services into a single unified inventory:
   - Block Volumes: Query via `blockstorage_client.list_volumes()` across all ADs.
   - Boot Volumes: Query via `blockstorage_client.list_boot_volumes()` across all ADs.
   - Object Storage Buckets: Query via `object_storage_client.list_buckets()`.
   - Explicitly tag every record in the `storage_type` column as either `Block Volume`, `Boot Volume`, or `Object Storage Bucket`.

3. Storage Attributes Extraction:
   Format into the following CSV columns:
   - Placement & Location: `compartment_name`, `compartment_id`, `availability_domain`
   - Resource Details: `resource_name`, `resource_id`, `storage_type`
   - Capacity & Performance: `size_gb`, `object_count`, `storage_tier_performance`
   - Association & Security: `attached_to_instance_id`, `attachment_type`, `public_access_type`, `encryption_key_id`, `auto_tiering_versioning`, `time_created`

4. API Resiliency & Pagination:
   - Use `oci.pagination.list_call_get_all_results` across all listing API endpoints to guarantee complete data collection.
   - Wrap SDK calls in robust try-except error handling to handle permission denials, missing entities, or API rate limiting (`429`).

5. File Output & Direct Object Storage Upload:
   - Write all aggregated inventory records locally to `oci_all_storage_inventory.csv` using Python's `csv.DictWriter`.
   - Validate destination bucket existence using `object_storage_client.get_bucket()`.
   - Upload the generated file using `object_storage_client.put_object()`.
   - Print clear terminal status logs confirming local file creation and successful Object Storage upload details.
```



**step 2:-**

```py
import csv
import sys
import os
import oci

# ==============================================================================
# CONFIGURATION PARAMETERS
# ==============================================================================
# Target parent compartment OCID where discovery will begin
PARENT_COMPARTMENT_OCID = "ocid1.compartment.oc1..exampleuniqueid"

# Destination OCI Object Storage Bucket Name for CSV upload
BUCKET_NAME = "my-inventory-bucket"

# Local output CSV file path
CSV_FILENAME = "oci_all_storage_inventory.csv"

# Object Storage Namespace (Set to None to let the script resolve it dynamically)
OBJECT_STORAGE_NAMESPACE = None


# ==============================================================================
# SECTION 1: AUTHENTICATION & CLIENT INITIALIZATION
# ==============================================================================
def initialize_oci_clients():
    """
    Initializes OCI SDK Clients with dynamic fallback authentication.
    Attempts local OCI config file (~/.oci/config) first, falling back to 
    Instance Principals or Cloud Shell Resource Principal authentication.
    """
    config = {}
    signer = None

    # Step 1.1: Try primary authentication using local OCI config file
    try:
        config = oci.config.from_file()
        oci.config.validate_config(config)
        print("[AUTH] Successfully authenticated using local OCI config file.")
    except Exception as config_err:
        print(f"[AUTH] Local OCI config load failed ({config_err}). Falling back to Instance/Resource Principals...")
        
        # Step 1.2: Try Instance Principals / Cloud Shell Resource Principal authentication
        try:
            signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
            print("[AUTH] Successfully authenticated using Instance Principals.")
        except Exception as ip_err:
            try:
                signer = oci.auth.signers.get_composite_signer_with_resource_principal()
                print("[AUTH] Successfully authenticated using Cloud Shell Delegation Token.")
            except Exception as cs_err:
                print(f"[CRITICAL AUTH ERROR] Failed all authentication mechanisms: {cs_err}")
                sys.exit(1)

    # Step 1.3: Instantiate required OCI SDK Service Clients
    try:
        identity_client = oci.identity.IdentityClient(config=config, signer=signer)
        blockstorage_client = oci.core.BlockstorageClient(config=config, signer=signer)
        compute_client = oci.core.ComputeClient(config=config, signer=signer)
        object_storage_client = oci.object_storage.ObjectStorageClient(config=config, signer=signer)
        
        return identity_client, blockstorage_client, compute_client, object_storage_client, config
    except Exception as e:
        print(f"[CRITICAL ERROR] Failed to initialize OCI service clients: {e}")
        sys.exit(1)


# ==============================================================================
# SECTION 2: RECURSIVE COMPARTMENT DISCOVERY
# ==============================================================================
def get_all_child_compartments(identity_client, parent_id, compartment_map):
    """
    Recursively discovers all active nested child compartments under parent_id
    and builds an in-memory mapping of compartment_id -> compartment_name.
    """
    try:
        # Step 2.1: Use SDK pagination helper to list all compartments in parent
        compartments = oci.pagination.list_call_get_all_results(
            identity_client.list_compartments,
            compartment_id=parent_id,
            access_level="ACCESSIBLE",
            compartment_id_in_subtree=False
        ).data

        for comp in compartments:
            # Step 2.2: Process active compartments only
            if comp.lifecycle_state == oci.identity.models.Compartment.LIFECYCLE_STATE_ACTIVE:
                compartment_map[comp.id] = comp.name
                print(f"[COMPARTMENT DISCOVERY] Found child compartment: {comp.name} ({comp.id})")
                
                # Step 2.3: Recursive call to traverse nested levels
                get_all_child_compartments(identity_client, comp.id, compartment_map)

    except oci.exceptions.ServiceError as e:
        print(f"[WARNING] Service error during compartment discovery under {parent_id}: {e.message}")
    except Exception as e:
        print(f"[WARNING] Unexpected error discovering compartments under {parent_id}: {e}")


# ==============================================================================
# SECTION 3: STORAGE RESOURCE EXTRACTION
# ==============================================================================
def get_availability_domains(identity_client, compartment_id):
    """Retrieves all Availability Domains for a tenancy/compartment."""
    try:
        ads = oci.pagination.list_call_get_all_results(
            identity_client.list_availability_domains,
            compartment_id=compartment_id
        ).data
        return [ad.name for ad in ads]
    except Exception as e:
        print(f"[WARNING] Could not list Availability Domains: {e}")
        return []


def build_volume_attachment_maps(compute_client, compartment_id):
    """
    Creates lookup dictionaries mapping volume OCIDs to attached Instance OCIDs
    and Attachment Types (e.g., iSCSI, Paravirtualized).
    """
    attachment_map = {}
    attachment_type_map = {}
    try:
        # Step 3.1: Fetch volume attachments in compartment
        attachments = oci.pagination.list_call_get_all_results(
            compute_client.list_volume_attachments,
            compartment_id=compartment_id
        ).data

        for att in attachments:
            if att.lifecycle_state == oci.core.models.VolumeAttachment.LIFECYCLE_STATE_ATTACHED:
                attachment_map[att.volume_id] = att.instance_id
                attachment_type_map[att.volume_id] = att.attachment_type
    except Exception as e:
        print(f"[WARNING] Could not retrieve volume attachments for compartment {compartment_id}: {e}")

    return attachment_map, attachment_type_map


def collect_block_volumes(blockstorage_client, compartment_id, comp_name, ads, att_map, att_type_map):
    """Extracts metadata for all Block Volumes across all Availability Domains."""
    records = []
    for ad in ads:
        try:
            volumes = oci.pagination.list_call_get_all_results(
                blockstorage_client.list_volumes,
                compartment_id=compartment_id,
                availability_domain=ad
            ).data

            for vol in volumes:
                if vol.lifecycle_state == oci.core.models.Volume.LIFECYCLE_STATE_TERMINATED:
                    continue

                # Map attached compute instance details
                inst_id = att_map.get(vol.id, "Unattached")
                att_type = att_type_map.get(vol.id, "N/A")
                vpus = f"{vol.vpus_per_gb} VPUs/GB" if vol.vpus_per_gb is not None else "Default"
                kms_key = vol.kms_key_id if vol.kms_key_id else "Oracle-Managed"

                records.append({
                    "compartment_name": comp_name,
                    "compartment_id": compartment_id,
                    "availability_domain": vol.availability_domain,
                    "resource_name": vol.display_name,
                    "resource_id": vol.id,
                    "storage_type": "Block Volume",
                    "size_gb": vol.size_in_gbs,
                    "object_count": "N/A",
                    "storage_tier_performance": vpus,
                    "attached_to_instance_id": inst_id,
                    "attachment_type": att_type,
                    "public_access_type": "Private/NA",
                    "encryption_key_id": kms_key,
                    "auto_tiering_versioning": vol.autotiering if hasattr(vol, 'autotiering') and vol.autotiering else "Disabled",
                    "time_created": vol.time_created.isoformat() if vol.time_created else "N/A"
                })
        except Exception as e:
            print(f"[WARNING] Failed gathering Block Volumes in AD {ad} / Compartment {comp_name}: {e}")
    return records


def collect_boot_volumes(blockstorage_client, compartment_id, comp_name, ads, att_map, att_type_map):
    """Extracts metadata for all Boot Volumes across all Availability Domains."""
    records = []
    for ad in ads:
        try:
            boot_volumes = oci.pagination.list_call_get_all_results(
                blockstorage_client.list_boot_volumes,
                compartment_id=compartment_id,
                availability_domain=ad
            ).data

            for bvol in boot_volumes:
                if bvol.lifecycle_state == oci.core.models.BootVolume.LIFECYCLE_STATE_TERMINATED:
                    continue

                inst_id = att_map.get(bvol.id, "Unattached")
                att_type = att_type_map.get(bvol.id, "N/A")
                vpus = f"{bvol.vpus_per_gb} VPUs/GB" if bvol.vpus_per_gb is not None else "Default"
                kms_key = bvol.kms_key_id if bvol.kms_key_id else "Oracle-Managed"

                records.append({
                    "compartment_name": comp_name,
                    "compartment_id": compartment_id,
                    "availability_domain": bvol.availability_domain,
                    "resource_name": bvol.display_name,
                    "resource_id": bvol.id,
                    "storage_type": "Boot Volume",
                    "size_gb": bvol.size_in_gbs,
                    "object_count": "N/A",
                    "storage_tier_performance": vpus,
                    "attached_to_instance_id": inst_id,
                    "attachment_type": att_type,
                    "public_access_type": "Private/NA",
                    "encryption_key_id": kms_key,
                    "auto_tiering_versioning": "N/A",
                    "time_created": bvol.time_created.isoformat() if bvol.time_created else "N/A"
                })
        except Exception as e:
            print(f"[WARNING] Failed gathering Boot Volumes in AD {ad} / Compartment {comp_name}: {e}")
    return records


def collect_object_storage_buckets(object_storage_client, namespace, compartment_id, comp_name):
    """Extracts metadata and metrics for all Object Storage Buckets in a compartment."""
    records = []
    try:
        buckets = oci.pagination.list_call_get_all_results(
            object_storage_client.list_buckets,
            namespace_name=namespace,
            compartment_id=compartment_id
        ).data

        for bucket_summary in buckets:
            try:
                # Retrieve full bucket details for metadata and size/count fields
                b = object_storage_client.get_bucket(
                    namespace_name=namespace,
                    bucket_name=bucket_summary.name,
                    fields=["approximateCount", "approximateSize"]
                ).data

                # Size conversion from Bytes to GB
                approx_size_gb = round(b.approximate_size / (1024 ** 3), 4) if b.approximate_size else 0.0
                kms_key = b.kms_key_id if b.kms_key_id else "Oracle-Managed"
                auto_tier = b.auto_tiering if b.auto_tiering else "Disabled"
                versioning_state = b.versioning if b.versioning else "Disabled"

                records.append({
                    "compartment_name": comp_name,
                    "compartment_id": compartment_id,
                    "availability_domain": "Global",
                    "resource_name": b.name,
                    "resource_id": b.id,
                    "storage_type": "Object Storage Bucket",
                    "size_gb": approx_size_gb,
                    "object_count": b.approximate_count if b.approximate_count else 0,
                    "storage_tier_performance": b.storage_tier if b.storage_tier else "Standard",
                    "attached_to_instance_id": "N/A",
                    "attachment_type": "N/A",
                    "public_access_type": b.public_access_type,
                    "encryption_key_id": kms_key,
                    "auto_tiering_versioning": f"Versioning:{versioning_state}|AutoTier:{auto_tier}",
                    "time_created": b.time_created.isoformat() if b.time_created else "N/A"
                })
            except Exception as b_err:
                print(f"[WARNING] Failed to inspect Object Storage bucket {bucket_summary.name}: {b_err}")
    except Exception as e:
        print(f"[WARNING] Failed listing Object Storage buckets in compartment {comp_name}: {e}")

    return records


# ==============================================================================
# SECTION 4: CSV EXPORT & OBJECT STORAGE UPLOAD
# ==============================================================================
def write_csv_locally(records, filename):
    """Writes accumulated records locally using csv.DictWriter."""
    fieldnames = [
        "compartment_name", "compartment_id", "availability_domain",
        "resource_name", "resource_id", "storage_type",
        "size_gb", "object_count", "storage_tier_performance",
        "attached_to_instance_id", "attachment_type", "public_access_type",
        "encryption_key_id", "auto_tiering_versioning", "time_created"
    ]

    try:
        with open(filename, mode="w", newline="", encoding="utf-8") as csv_file:
            writer = csv.DictWriter(csv_file, fieldnames=fieldnames)
            writer.writeheader()
            writer.writerows(records)
        print(f"\n[LOCAL CSV] Inventory saved locally to '{filename}' ({len(records)} total records).")
        return True
    except Exception as e:
        print(f"[CRITICAL ERROR] Failed to write CSV file locally: {e}")
        return False


def upload_to_object_storage(object_storage_client, namespace, bucket_name, local_filepath):
    """Validates bucket existence and uploads the CSV file via put_object API."""
    object_name = os.path.basename(local_filepath)
    try:
        # Step 4.1: Validate target bucket availability
        print(f"\n[UPLOAD] Validating bucket '{bucket_name}' in namespace '{namespace}'...")
        object_storage_client.get_bucket(namespace_name=namespace, bucket_name=bucket_name)

        # Step 4.2: Perform upload
        with open(local_filepath, "rb") as file_data:
            object_storage_client.put_object(
                namespace_name=namespace,
                bucket_name=bucket_name,
                object_name=object_name,
                put_object_body=file_data,
                content_type="text/csv"
            )
        print(f"[UPLOAD SUCCESS] Successfully uploaded '{local_filepath}' to OCI Object Storage!")
        print(f"               -> Target Bucket: {bucket_name}")
        print(f"               -> Object Path:   {object_name}")

    except oci.exceptions.ServiceError as se:
        print(f"\n[UPLOAD ERROR] OCI Service Error during Object Storage upload: {se.message} (Status: {se.status})", file=sys.stderr)
        print(f"[NOTE] The local inventory file '{local_filepath}' remains safely preserved.", file=sys.stderr)
    except Exception as e:
        print(f"\n[UPLOAD ERROR] Failed uploading CSV to Object Storage: {e}", file=sys.stderr)
        print(f"[NOTE] The local inventory file '{local_filepath}' remains safely preserved.", file=sys.stderr)


# ==============================================================================
# SECTION 5: MAIN EXECUTION FLOW
# ==============================================================================
def main():
    print("=" * 80)
    print("      OCI COMPREHENSIVE STORAGE RESOURCES INVENTORY SCRIPT")
    print("=" * 80)

    # Step 5.1: Initialize authentication & SDK clients
    identity_client, blockstorage_client, compute_client, object_storage_client, config = initialize_oci_clients()

    # Step 5.2: Resolve Object Storage Namespace dynamically if not set
    global OBJECT_STORAGE_NAMESPACE
    if not OBJECT_STORAGE_NAMESPACE:
        try:
            OBJECT_STORAGE_NAMESPACE = object_storage_client.get_namespace().data
            print(f"[INIT] Resolved Object Storage Namespace: {OBJECT_STORAGE_NAMESPACE}")
        except Exception as e:
            print(f"[CRITICAL ERROR] Could not resolve Object Storage Namespace: {e}")
            sys.exit(1)

    # Step 5.3: Build Compartment Hierarchy Mapping
    compartment_map = {}
    
    # Resolve parent compartment name
    try:
        parent_comp = identity_client.get_compartment(PARENT_COMPARTMENT_OCID).data
        compartment_map[PARENT_COMPARTMENT_OCID] = parent_comp.name
        print(f"[COMPARTMENT DISCOVERY] Target Parent Compartment: {parent_comp.name} ({PARENT_COMPARTMENT_OCID})")
    except Exception as e:
        print(f"[WARNING] Could not fetch parent compartment details directly: {e}")
        compartment_map[PARENT_COMPARTMENT_OCID] = "Parent_Compartment"

    # Discover all nested child compartments recursively
    get_all_child_compartments(identity_client, PARENT_COMPARTMENT_OCID, compartment_map)
    print(f"[COMPARTMENT DISCOVERY] Complete. Found {len(compartment_map)} total compartment(s) to scan.\n")

    # Step 5.4: Discover Availability Domains
    ads = get_availability_domains(identity_client, PARENT_COMPARTMENT_OCID)

    # Step 5.5: Iterate compartments and aggregate storage resources
    all_storage_records = []

    for comp_id, comp_name in compartment_map.items():
        print(f"[SCANNING] Processing Compartment: '{comp_name}'...")

        # Build volume attachment maps for this compartment
        att_map, att_type_map = build_volume_attachment_maps(compute_client, comp_id)

        # 1. Collect Block Volumes
        bv_records = collect_block_volumes(blockstorage_client, comp_id, comp_name, ads, att_map, att_type_map)
        all_storage_records.extend(bv_records)

        # 2. Collect Boot Volumes
        boot_records = collect_boot_volumes(blockstorage_client, comp_id, comp_name, ads, att_map, att_type_map)
        all_storage_records.extend(boot_records)

        # 3. Collect Object Storage Buckets
        os_records = collect_object_storage_buckets(object_storage_client, OBJECT_STORAGE_NAMESPACE, comp_id, comp_name)
        all_storage_records.extend(os_records)

    # Step 5.6: Export to Local CSV
    if write_csv_locally(all_storage_records, CSV_FILENAME):
        # Step 5.7: Upload CSV directly to Object Storage
        upload_to_object_storage(object_storage_client, OBJECT_STORAGE_NAMESPACE, BUCKET_NAME, CSV_FILENAME)

    print("\n" + "=" * 80)
    print("      STORAGE INVENTORY AUDIT COMPLETED SUCCESSFULLY")
    print("=" * 80)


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

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0d8dd1f5-d1c2-44a1-9dae-180eda0d856c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/20ec4df5-9b3a-4398-b57b-0f8835ba33c4" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2f734b8d-9e80-4ad9-b18e-f311a3fae88e" />



**step 5:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/00f76f7a-da76-4a3d-bd25-6a7fc8460086" />


| compartment_name | compartment_id | availability_domain | resource_name | resource_id | storage_type | size_gb | object_count | storage_tier_performance | attached_to_instance_id | attachment_type | public_access_type | encryption_key_id | auto_tiering_versioning | time_created |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| flipkart_cmp | ocid1.compartment.oc1..aaaaaaaabz3l6a7ll3ymtfu2hnorq7aykfq5lv2kt25ffhr2wogrbthfanka | Global | flipkart_dev_resources_info_os | ocid1.bucket.oc1.iad.aaaaaaaalimwxozr2avyk5cwdrq6ic6jjcrhliuzjgnusnziqlo3rukq7lnq | Object Storage Bucket | 0.0 | 1 | Standard | N/A | N/A | NoPublicAccess | Oracle-Managed | Versioning:Disabled\|AutoTier:Disabled | 2026-09-17T09:20:26.777000+00:00 |
| flipkart_dev_spoke1_compute_and_storage_cmp | ocid1.compartment.oc1..aaaaaaaaxvdea4ksdx4ylw36nt4xnglfy3bwjvjayr45cg7ah723hnlwlmla | bVUk:US-ASHBURN-AD-1 | flipkart_dev_spoke1_app_vm_volume | ocid1.volume.oc1.iad.abuwcljtbswvdmufjddu3cza6bhmf2vpkzehthy6mjdkrwafcqde5htzpbta | Block Volume | 50 | N/A | 0 VPUs/GB | ocid1.instance.oc1.iad.anuwcljth2vcsdqchde6rog537izjglbkenh2fw5unxc7mnjg4366cyjgzsq | iscsi | Private/NA | Oracle-Managed | Disabled | 2026-09-17T08:54:00.708000+00:00 |
| flipkart_dev_spoke1_compute_and_storage_cmp | ocid1.compartment.oc1..aaaaaaaaxvdea4ksdx4ylw36nt4xnglfy3bwjvjayr45cg7ah723hnlwlmla | bVUk:US-ASHBURN-AD-1 | flipkart_dev_spoke1_web_vm (Boot Volume) | ocid1.bootvolume.oc1.iad.abuwcljt4wclwrqdktc7xlxwbbdavhp6qmxlsamxqztamwwdddnl43pmvuzq | Boot Volume | 70 | N/A | 10 VPUs/GB | Unattached | N/A | Private/NA | Oracle-Managed | N/A | 2026-09-17T08:32:52.169000+00:00 |
| flipkart_dev_spoke1_compute_and_storage_cmp | ocid1.compartment.oc1..aaaaaaaaxvdea4ksdx4ylw36nt4xnglfy3bwjvjayr45cg7ah723hnlwlmla | bVUk:US-ASHBURN-AD-1 | flipkart_dev_spoke1_app_vm (Boot Volume) | ocid1.bootvolume.oc1.iad.abuwcljto7eiwogmprdqivaemlzsdkiesifjj4ty4edy7ptdkt7uss7ujgua | Boot Volume | 70 | N/A | 10 VPUs/GB | Unattached | N/A | Private/NA | Oracle-Managed | N/A | 2026-09-17T08:32:52.196000+00:00 |
| flipkart_dev_hub_compute_and_storage_cmp | ocid1.compartment.oc1..aaaaaaaa2o6qsb43o37cj4nxqkax7dkjbql7rt6eti2vhoirwfe4etrgdgea | bVUk:US-ASHBURN-AD-1 | flipkart_dev_hub_vm_volume | ocid1.volume.oc1.iad.abuwcljt3u4dmw6353hya2r6hzocjhmcn2bofva42jdhypiosdqrvyd4gyqa | Block Volume | 60 | N/A | 0 VPUs/GB | Unattached | N/A | Private/NA | Oracle-Managed | Disabled | 2026-09-17T08:59:31.316000+00:00 |
| flipkart_dev_hub_compute_and_storage_cmp | ocid1.compartment.oc1..aaaaaaaa2o6qsb43o37cj4nxqkax7dkjbql7rt6eti2vhoirwfe4etrgdgea | bVUk:US-ASHBURN-AD-1 | flipkart_dev_hub_vm (Boot Volume) | ocid1.bootvolume.oc1.iad.abuwcljtmjfzajhvn4n7af775hqrj2rgtw4rmtau2ggi6clrhk6jftu2kd7q | Boot Volume | 70 | N/A | 10 VPUs/GB | Unattached | N/A | Private/NA | Oracle-Managed | N/A | 2026-09-17T08:32:52.145000+00:00 |






