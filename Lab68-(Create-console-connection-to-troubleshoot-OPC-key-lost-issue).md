**step 1:** 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/259afe1e-56ef-448e-a51f-6ae0c7c27146" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a3f743a6-299d-41a3-837f-1022baa7142a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/51a8058c-0013-4ba2-8060-69da1e201d21" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/927c216d-bbf7-45a1-b9ed-ac073e6e78fa" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/699bc89b-0895-4ddf-a28b-b78919ad1c06" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ed0cf166-173e-4b83-8b74-01c28329f965" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d7f9b9d2-4edc-4431-bc4b-c5a6f331dc1a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cee9df84-5f40-4406-87af-052028fd250f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f9eeda44-1a13-498a-8525-bc2df42bef58" />


**step 2:** When the GRUB boot menu appears on your serial console screen, press any key to stop the countdown.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/649346f1-43e4-43ce-802d-3acf603c1d73" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/24751f5d-13a0-4f91-997f-6baf8a1767bb" />


**step 3:** Press the letter `e` on your keyboard to edit the boot parameters of that entry.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/24751f5d-13a0-4f91-997f-6baf8a1767bb" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c05f2fbf-1a92-4586-af51-5b03de297ab1" />


**step 4:** A screen full of code will appear. Use your arrow keys to scroll down until you find the long line starting with `linux` and go to the very end of that line and then Type a space and add: `init=/bin/bash`.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/31f0a23c-a0ae-45cb-bdfc-89e80207b65a" />


**step 5:** Press `Ctrl + X` (or `F10`) to boot using these modified settings. This will drop you into an emergency rescue shell.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dbcc7967-59cd-4332-ab01-946714e8e05a" />


**step 6:** Remount the root file system as read-write.

```bash
mount -o remount,rw /
```
```bash
mount | grep " / "
```
```bash
/usr/sbin/load_policy -i
```
```bash
cd /home/opc/.ssh && ls -l
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b15c174d-b438-401e-a235-bd5666516ba6" />


**step 7:** Taking the backup of the existing key.

```bash
cp authorized_keys authorized_keys.bak && ls -l
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d1733391-38ca-4690-a330-3db89aa1bb20" />


**step 8:** Adding new public key.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7aba93c6-e5a5-4d00-bb71-3946075fc54e" />


**step 9:** Change the permission of the new added key.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/43f14d2d-750d-4c50-abe9-f69ab38ea7ed" />

**step 10:** Reboot.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f23f4363-aca3-48d9-a34d-ef0f4396053a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/09f92a10-f7e1-4be2-8eef-4ec67129d5c7" />











