# Volumes
A Block Volume is a virtual, detachable hard drive that you can attach to a single compute instance (virtual machine or bare metal server) in the cloud. It is designed for persistent, high-performance block storage. Unlike the local storage on a compute instance, which is ephemeral and deleted when the instance is terminated, data on a Block Volume persists independently of the instance's lifecycle. This allows you to detach a volume from one instance and reattach it to another without any data loss.

---

# Volume Group
A volume group is a management container that lets you group together multiple volumes—both boot volumes and block volumes—to manage them as a single entity.

## Backup Limitation
You can modify a Volume Group after backup, but backups taken before and after the change are not compatible for group restore.
* ***Example:*** You create a Volume Group with Volumes A, B, and C. You take a backup. Later, you add Volume D to the group.
* ***Result:*** Your old backup (with A,B,C) and your new backup (with A,B,C,D) are now incompatible. You cannot restore them together as a single group.
* ***Solution:*** When you change the group, create a new Volume Group for the new set of volumes.

***Example***
* Volume Group `"AppGroup" = [Volume-A (Boot), Volume-B (App Code), Volume-C (Database)]`. You create Backup `Backup-Oct1` - this contains exactly A, B, C
* 3 months later, you add `Volume-D (Logs)` to AppGroup. 
Now `AppGroup = [Volume-A, Volume-B, Volume-C, Volume-D]`. You create Backup `Backup-Jan1` - this contains A, B, C, D
* Delete or keep old Group (Your choice).



---

# Attachment + Formatting + Mounting
When you attach a Block Volume to an instance, the full process has three distinct steps:

```
Step 1: ATTACH (OCI level) 
   ↓
Step 2: FORMAT (Create filesystem) - ONLY for new empty volumes
   ↓
Step 3: MOUNT (Make accessible to OS)
```
***Scenario 1: Brand New, Empty Volume (FORMAT REQUIRED)***<br>
You create a new Block Volume in OCI (50 GB, 100 GB, etc.) - it's completely raw storage, like a blank hard drive.<br>
After attaching to your Linux/Windows instance:
  * The OS sees the device _(e.g., /dev/sdb or Disk 2)_.
  * But it has no filesystem - _the OS doesn't know how to organize files on it._
  * You MUST format it to create a filesystem _(ext4, xfs, NTFS, etc.)_

```
# Step 1: Attach via OCI Console/CLI

# Step 2: Check the volume appears
lsblk
# Output: sdb      8:16   0   50G  0 disk

# Step 3: FORMAT (create filesystem)
sudo mkfs.ext4 /dev/sdb

# Step 4: MOUNT (make accessible)
sudo mkdir /mnt/mydata
sudo mount /dev/sdb /mnt/mydata
```

***Why need to make directory while mount to volume***<br>
In Linux, everything is treated as a file including devices, directories and even running processes.
* ***Problem :*** Writing directly to `/dev/sdb` bypasses the filesystem entirely. You get the raw data with no organization - no filenames, no permission, no timestamp.
* ***Solution :*** A directory **(mount point)** is required that provides the filesystem structure **(folder, files permission)** that humans and applications expect.

**Mounting = attaching a filesystem to a directory so it becomes accessible.**

---

***Scenario 2: Existing Volume with Data (NO FORMAT REQUIRED)***<br>
You have a volume that already contains data (maybe you detached it from another instance, or restored from a backup).<br>
After attaching to a new instance:
  * The volume already has a filesystem on it
  * The OS can read it immediately
  * You DO NOT format (formatting would wipe all data!)
  * You just need to mount it

```
# Volume already has data from previous use
sudo mount /dev/sdb /mnt/mydata

# All previous files are immediately accessible
ls /mnt/mydata
# Output: existing files appear instantly
```




---

# Cloud Volume Concept

* ***Problem :*** A single block volume cannot combine storage from multiple disks into one logical unit at the OS level.
* In cloud, you can extend a block volume, but combining multiple volumes requires Logical Volume Management.
* ***Solution :*** Create multiple block volumes (cloud level) and use Logical Volume Management (LVM) to combine them.
* ***Result***
  * ***Background :*** 1 disk + 1 disk = 1 volume group.
  * ***End user sees :*** only 2 GB total (combined).
* ***The Flow :*** `Raw Disk --> PV --> VG --> LV --> Format --> Mount`   

## Diagram LVM

```
BACKGROUND (What cloud/admin does):
┌─────────┐     ┌─────────┐
│ Disk A  │     │ Disk B  │
│  1GB    │     │  1GB    │
└────┬────┘     └────┬────┘
     │               │
     ▼               ▼
  PVcreate        PVcreate
     │               │
     └───────┬───────┘
             ▼
        Volume Group
         (my_group)
             │
             ▼
      Logical Volume
         (my_lv)
             │
             ▼
        Format (mkfs)
             │
             ▼
         Mount point
         (/mnt/data)

USER SEES:
┌─────────────────┐
│ /mnt/data       │
│ Total: 2GB      │
│ Used: 500MB     │
│ Free: 1.5GB     │
└─────────────────┘
```

```
DETAILED BACKGROUND (What cloud/admin does):

┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 1: Raw Disks (Attach two 1GB volumes from OCI console)             │
│                                                                         │
│ ┌─────────┐     ┌─────────┐                                             │
│ │ Disk A  │     │ Disk B  │                                             │
│ │  1GB    │     │  1GB    │                                             │
│ └────┬────┘     └────┬────┘                                             │
│      │               │                                                  │
│      ▼               ▼                                                  │
│  /dev/sdb        /dev/sdc                                               │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 2: PVcreate (Format raw disks as Physical Volumes)                 │
│                                                                         │
│ Command 1: sudo pvcreate /dev/sdb                                       │
│ Command 2: sudo pvcreate /dev/sdc                                       │
│                                                                         │
│      ▼               ▼                                                  │
│   PV (sdb)        PV (sdc)                                              │
│   1GB             1GB                                                   │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 3: Volume Group (Combine PVs into one group)                       │
│                                                                         │
│ Command: sudo vgcreate my_group /dev/sdb /dev/sdc                       │
│                                                                         │
│      └───────┬───────┘                                                  │
│              ▼                                                          │
│        Volume Group                                                     │
│         (my_group)                                                      │
│         Total: 2GB                                                      │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 4: Logical Volume (Create LV from the VG)                          │
│                                                                         │
│ Command: sudo lvcreate -l 100%FREE -n my_lv my_group                    │
│                                                                         │
│              ▼                                                          │
│        Logical Volume                                                   │
│           (my_lv)                                                       │
│           2GB                                                           │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 5: Format (Create filesystem on LV)                                │
│                                                                         │
│ Command: sudo mkfs.ext4 /dev/my_group/my_lv                             │
│                                                                         │
│              ▼                                                          │
│      Filesystem (ext4)                                                  │
│         on /dev/my_group/my_lv                                          │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 6: Mount (Make accessible to user)                                 │
│                                                                         │
│ Command 1: sudo mkdir -p /mnt/data                                      │
│ Command 2: sudo mount /dev/my_group/my_lv /mnt/data                     │
│                                                                         │
│              ▼                                                          │
│         Mount point                                                     │
│         (/mnt/data)                                                     │
└─────────────────────────────────────────────────────────────────────────┘


USER SEES:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│ $ df -h /mnt/data                                                       │
│                                                                         │
│ Filesystem                    Size  Used Avail Use% Mounted on          │
│ /dev/mapper/my_group-my_lv    2.0G   20K  1.9G   1% /mnt/data           │
│                                                                         │
│ ┌─────────────────────────────────────────────────────────────┐         │
│ │ /mnt/data                                                   │         │
│ │ Total: 2GB                                                  │         │
│ │ Used: 20KB                                                  │         │
│ │ Free: 1.9GB                                                 │         │
│ └─────────────────────────────────────────────────────────────┘         │
│                                                                         │
│ User thinks: "I have one 2GB disk"                                      │
│ Reality: Two 1GB disks combined via LVM                                 │
└─────────────────────────────────────────────────────────────────────────┘
```