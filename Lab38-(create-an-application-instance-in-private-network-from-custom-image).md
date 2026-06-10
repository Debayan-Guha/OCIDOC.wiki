# Image types

* **Hardened Image :** An OS with security tweaks pre-applied (weak passwords removed, unnecessary ports closed, logging enabled). Ready for production.
* **Custom Image :** Your own saved snapshot of an instance after installing your apps. Clone it anytime.
* **Hardened Software :** An application compiled with security flags, run with least privileges. No default passwords, no unnecessary features.


# Steps to create custom image

* **Step 1:** Install Required Applications on the Instance
```
sudo dnf install telnet zip curl -y
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/61684594-e935-4640-815d-bbd41db7be72" />

```
dnf list installed telnet zip curl
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fe7143d6-5be4-47cc-9ca8-d1a1af7887f4" />



* **Step 2:** Create the Image via OCI Console.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3bdaf6f7-19c0-4448-a2c2-87e96f4ba95c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8d909074-62e9-4102-9b6f-1e657c94b6dc" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2f22a736-f19a-46de-b231-24b3bb624d28" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/94becc02-f904-461d-9421-ca694fcc2cab" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b036a4d5-f091-4540-8dfc-b7a48e94c0a4" />



* **Step 3:** Create an instance with the custom image.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/84e84ec8-48ed-4c07-ba94-f08fbc768bf4" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d46f8fdd-6bd2-4642-bac2-7c203a695e53" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9793e431-f146-4473-8869-806e743b49bc" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ddc4fa2e-b4d2-4e56-a34d-3446aa2e3932" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/08ae1a67-a290-4825-b651-789b20f42ba8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/95c5cc59-d333-445c-a869-1d511a1e5b8b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0b174891-c9d4-4233-892d-4f041302f9d2" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8996a99d-4d63-4e71-8b80-b7fa50e91e5e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5cd85ecc-560c-43e4-b71b-1295a0937443" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2b347149-642c-4e01-ae16-f9102a08063c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/72fcae54-74d0-4946-9846-ded81d12913c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f300706d-7b61-4f8d-a4c5-d56f2b265396" />












