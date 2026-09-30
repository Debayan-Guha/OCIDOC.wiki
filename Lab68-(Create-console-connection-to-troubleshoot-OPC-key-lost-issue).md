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


**step 4:** A screen full of code will appear. Use your arrow keys to scroll down until you find the long line starting with `linux` and go to the very end of that line and then Type a space and add: `rd.break`.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/15b9287e-6d52-45b0-bdff-10bc5a0c8c64" />


**step 5:** Press `Ctrl + X` (or `F10`) to boot using these modified settings. This will drop you into an emergency rescue shell.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9c2e93e9-b400-4181-885c-f699a9217a2d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ccf56f08-4fdf-40b3-b9a0-3ff09edc80fe" />


**step 6:** Remount the root file system as read-write.

```bash
mount -o remount,rw /sysroot
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/18844dca-955e-4dbc-9f36-dd42ec6259d9" />



**step 7:** Chroot into the system environment.

```bash
chroot /sysroot
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1572df8b-cb01-4910-95ff-4a99837b1cb8" />


**step 8:** Set a password for the `opc` user.

```bash
passwd opc
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/61fccc1b-2849-4cd1-861c-b64dfb74c9ef" />



**step 9:** Permit `root`/`opc` password logins via the console. ***Oracle Linux instances explicitly block password logins for the opc user over a local connection by default, even if a password is valid.***

```bash
# Permit root/opc password logins via the console

echo "ttyS0" >> /etc/securetty
echo "tty1" >> /etc/securetty
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/89b7c966-2f98-4282-88e2-743914abc660" />


**step 10:** Exit and reboot.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4f9c7a19-6679-4913-aa5c-1439d0e3fc72" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/92dbf756-a6d6-48c1-a0d5-eb901cbcfeb1" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f23f4363-aca3-48d9-a34d-ef0f4396053a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/09f92a10-f7e1-4be2-8eef-4ec67129d5c7" />


**step 10:**









