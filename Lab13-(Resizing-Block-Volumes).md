# How to resize the Block Volume

* **step 1 :** Open the navigation menu (the "hamburger" icon) and go to Storage > Block Volumes.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6f75059d-9bc0-4127-b18c-8ca047bde5b1" />

* **step 2 :** Find the volume attached to your instance.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/acdc62ea-84e0-4cc5-a869-44df7c439b00" />

* **step 3 :** On the Volume Details page, click the Edit button at the top. Enter the new, larger size and click Update.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4cecfbd1-1486-4634-b3a2-a14c83075bf1" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8c4de414-84cf-4f11-9a8c-a89f7ee5ef1a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d1b497e7-fa31-4ecd-91ee-ce53f1c0b2ef" />

---

# How to configure the resized LV in VM

* **step 1 :** Log in to your instance via SSH and execute the copied Rescan Commands. After that verify the new device using the lsblk command.
```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
<img width="987" height="404" alt="image" src="https://github.com/user-attachments/assets/3738eab5-8d1b-4450-b1d0-367e55ce071d" />


* **step 2 :** Verify whether the partition exists.<br>
`sudo parted /dev/sdb print`
<img width="636" height="248" alt="image" src="https://github.com/user-attachments/assets/b682bbe1-a426-4880-ae95-f0c3ee3b3d2b" />

* **step 3 :** Increase the partition to new size.<br>
  * `sudo growpart /dev/sdb 1` : Grow the partition.

<img width="1018" height="535" alt="image" src="https://github.com/user-attachments/assets/361c1a61-ce91-416b-95ba-8a19a2ab3e8c" />

* **step 4 :** Resize the Physical Volume (LVM).<br>
`sudo pvresize /dev/sda1`
<img width="803" height="304" alt="image" src="https://github.com/user-attachments/assets/d9139f71-2b87-4d14-8354-f6fbd6d25265" />

* **step 5 :** Extend the Logical Volume.<br>
`lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01`
<img width="1107" height="341" alt="image" src="https://github.com/user-attachments/assets/5d49a569-b8bf-474c-a283-770fd23bdeef" />

* **step 6 :** Grow the Filesystem.<br>
`resize2fs /dev/mapper/vg_u01-lv_u01`
<img width="782" height="317" alt="image" src="https://github.com/user-attachments/assets/2466f14a-bca1-4c45-80bf-fb61207623dc" />
<img width="923" height="451" alt="image" src="https://github.com/user-attachments/assets/de735742-93cf-4530-b042-0b83db6881c8" />




