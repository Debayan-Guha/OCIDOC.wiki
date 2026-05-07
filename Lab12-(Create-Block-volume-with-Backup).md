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

---

# How to Create and Attach a Block Volume to a VM

* **step 1:** Open the OCI menu and go to Storage -> Block Storage -> Block Volumes.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/da0949b6-7f85-4f95-ba38-171d9fdeec7e" />

* **step 2:** Click Create Block Volume.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/466c0971-1caf-4f55-88fa-bda28ca56759" />

* **step 3:** Provide a Name, select your Availability Domain, and specify the Size and Performance tier.
  * Availability Domain will be same as the instance's Availability Domain.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/41401248-4f11-4881-b233-27c9e1445ab4" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d55dca4a-aaeb-4d03-a596-86b19bb247be" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/eb409b9e-5f79-4676-a7a1-dc2d15c54ac8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/04f7160a-a7ae-4900-84d7-0068c74f877b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d714a76c-58a6-42eb-82fc-b511a35f30e1" />

* **step 4:** Click Create Block Volume at the bottom of the form.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1374c6e2-92db-4fbf-bbf6-870790a411b3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/70eeb5f7-775f-4371-b104-174fb0712c22" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6b19315a-9e5c-4f40-bfb9-a35a1451029d" />

* **step 5:** Once the volume is "Available," go to Compute -> Instances and select your target instance.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f8daaeaf-6c4b-444e-96e7-2af4c43de105" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/167222e0-d922-4fd5-834d-b2965bb68e15" />

* **step 6:** Under Resources, click Attached Block Volumes and then click Attach Block Volume.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f1d4c78d-420e-407c-8550-0c993984b215" />

* **step 7:** Choose your Attachment Type (iSCSI or Paravirtualized), select the volume, and click Attach.
  * ***iSCSI :*** This is a standard protocol that provides better performance, making it suitable for most production workloads. After attaching the volume via the OCI console, you must log into the instance and run a few standard commands (using tools like iscsiadm) to connect to the volume. `They support bare metal + VM`.
  * ***Paravirtualized :*** This simplifies the process by making the volume available to the OS immediately upon attachment, requiring no manual command-line configuration from within the instance. However, it has slightly lower maximum IOPS performance compared to iSCSI due to virtualization overhead. `It is exclusively to VMs and do not work on bare metal`.



<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/daf0bb1f-cffc-4e06-9504-2c40c46c6323" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/09ae29e4-9494-4f30-916f-9be248931ebf" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a3d168db-37ec-4209-9dd9-58659f7c5846" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f9cd889c-561e-4654-9a8b-2eb8a07692f3" />

* **step 8:** If using iSCSI, click the three dots next to the volume, select iSCSI Commands & Information, and copy the commands to run on your instance OS.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e51acae6-282a-4c83-8dcf-ac32de8a3b47" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b59c4d2f-0628-43cb-82a6-63e4d5f54262" />

---

# How to Configure a Block Volume on a VM

* **step 1:** Log in to your instance via SSH and execute the copied iSCSI Attach Commands to register the volume with the operating system. After that verify the new device using the `lsblk` command.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/45a3b149-2c0b-4203-8fa1-c3d9401feb8c" />


* **step 2:** Create a new partition (it is not mandatory to create partition for LVM) and format the disk with a file system using commands.

   * `df -h` : command in Linux reports the amount of available and consumed storage space on your file systems.
     * `df (Disk Free)`: Summarises the disk space usage of all mounted file systems. 
     * `-h (Human-Readable)`: Converts the output sizes from 1K blocks (the default) into a more readable format like Megabytes (M) and Gigabytes (G). 

<img width="742" height="285" alt="image" src="https://github.com/user-attachments/assets/974a2272-285e-4389-ab14-8e506ace8d3b" />

   * `fdisk /dev/sdb` : (fixed disk) is a command-line utility used to create, delete, and modify partitions on a hard drive.

<img width="749" height="230" alt="image" src="https://github.com/user-attachments/assets/8f0e2b23-7b46-4f46-912d-2bcbccae9ee3" />
<img width="718" height="506" alt="image" src="https://github.com/user-attachments/assets/4425613f-a7bf-49d2-a2d8-c4679a701dc9" />

   * `pvcreate /dev/sdb1` : Format raw disks as Physical Volumes. Then we are verifying using `pvs` or `pvdisplay`.
     * `pvs` : Gives summary.
     * `pvdisplay` : Gives detailed view.

<img width="712" height="584" alt="image" src="https://github.com/user-attachments/assets/101949bc-b43e-4fc7-9b35-b8c9a5cd7a8c" />

   * `vgcreate vg_u01 /dev/sdb1` : Volume Group (Combine PV into one group)

<img width="434" height="573" alt="image" src="https://github.com/user-attachments/assets/997a976f-833e-4961-a4ac-13b80f7d517f" />

   * `lvcreate -l 12799 -n lv_u01 vg_u01` : Logical Volume (Create LV from the VG)
     * `lvcreate -l 100%FREE -n my_lv my_group` : The _-l 100%FREE_ part is a relative value. It tells LVM to look at the Volume Group (my_group), see how much unallocated space is left, and use every last bit of it.
       * Best for: When you don't want to do any math and just want the partition to be as large as possible.
     * `lvcreate -l 12799 -n lv_u01 vg_u01` : The _-l 12799_ part is an absolute value based on Physical Extents (PE). LVM divides disks into small chunks (usually 4MB each) called Extents. By typing _12799_ , you are saying _"Use exactly 12,799 chunks."_ The Math: _If your Extent size is 4MB, then 12799 * 4MB = roughly 50GB._
       * Best for: When you want a very specific size or want to leave exactly a certain amount of space left over for later.

<img width="742" height="134" alt="image" src="https://github.com/user-attachments/assets/93876d17-0a26-4010-a16c-7acb0c57178a" />
<img width="742" height="239" alt="image" src="https://github.com/user-attachments/assets/af8af7ba-2548-4c89-b097-db314c5c4eea" />


   * `ls -l /dev/mapper/vg_u01-lv_u01` :  checking if a "virtual drive" you created is actually plugged in and ready to use.

<img width="769" height="85" alt="image" src="https://github.com/user-attachments/assets/c8d3ffc7-faf3-4065-a419-9d260c0de1aa" />

   * `mkfs.ext4 /dev/mapper/vg_u01-lv_u01` : Format (Create filesystem on LV)

<img width="903" height="346" alt="image" src="https://github.com/user-attachments/assets/c89d13a1-a827-4cb8-b6ba-8b593e4ee5cf" />


* **step 3:** Create a mount point directory and mount the logical volume .

   * `mkdir /u01` + `mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01`

<img width="915" height="610" alt="image" src="https://github.com/user-attachments/assets/052d4fa2-5112-46d2-87cb-f8485be08fca" />


* **step 4:** Update the /etc/fstab file with the correct device and mount options (like _netdev,nofail) to ensure the volume mounts automatically after a reboot.

   * `vi /etc/fstab` + `/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2` : Mount this volume permanently in _/etc/fstab_ or else after server reboot this volume will be removed.

<img width="397" height="52" alt="image" src="https://github.com/user-attachments/assets/f05e31f0-ffae-4474-ba96-21000c2ac109" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e82b2a55-9b2e-4afa-be57-32836dd4c5ee" />

   * `mount -a` : "mount all" file systems listed in your /etc/fstab file.

<img width="792" height="335" alt="image" src="https://github.com/user-attachments/assets/ae09f61c-ebf8-46b6-8f88-cc721ad0b000" />


---

# How to detach a Block Volume on a VM

* **step 1:** Unmount the directory in Linux (umount /u01).
<img width="769" height="402" alt="image" src="https://github.com/user-attachments/assets/6d847559-c05d-4066-ad13-03c962d9d99a" />
<img width="778" height="337" alt="image" src="https://github.com/user-attachments/assets/9e1a0260-c2c2-45f4-bfbd-fc6bcf97c91b" />

* **step 2:** Run the iSCSI Disconnect commands in the terminal to tell the OS the disk is leaving.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0de8ef2f-2b61-4045-8167-f091324974e5" />
<img width="1304" height="117" alt="image" src="https://github.com/user-attachments/assets/edc9b94c-3afb-4ffb-b2b2-fca6410f7e72" />

* **step 3:** Remove the entry from /etc/fstab so the server doesn't crash on reboot.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5c86de92-34a6-459a-bdfb-d083f81b7abe" />
<img width="901" height="768" alt="image" src="https://github.com/user-attachments/assets/5000cb82-b92d-4957-9cb2-d6ea32f9de16" />


* **step 4:** Finally, click Detach in the OCI Console.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/70fad533-26ed-45a4-b844-cac25dcfb0ca" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6f212c26-1e8a-4843-8e55-f81acdb767af" />
















