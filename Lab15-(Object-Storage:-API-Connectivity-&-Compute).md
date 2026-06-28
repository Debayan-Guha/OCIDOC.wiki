# How to configure OCI CLI on a VM and upload a file to a bucket via terminal

* **step 1:** We want to upload scripts file to bucket. so, first we have to convert this file in .tar format
<img width="483" height="261" alt="image" src="https://github.com/user-attachments/assets/0098491c-cae5-482d-917f-5d1c3acdd049" />

```
tar -cvf scripts20260506.tar scripts
```
<img width="638" height="200" alt="image" src="https://github.com/user-attachments/assets/7ca8cdff-be5e-4ca0-b0c3-8cdbd9e533b2" />

* **step 2:** Download OCI cli package.
```
sudo dnf install python3
```
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/55991065-2198-4b99-86b8-f51f14fc569b" />

```
sudo dnf install python3-pip
```
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/745813a3-9497-4c06-8f77-a813749a7027" />

```
python3 -m pip install oci-cli --upgrade
```
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/6fb21623-b974-406c-89fe-0f9edf1fa411" />


* **step 3:** Configure the OCI CLI by running the setup command and providing your tenancy, user, and region details.

```bash
# OPTION A: Use this if the 'oci' tool is registered globally (Most common)
oci setup config

# OPTION B: Use this ONLY if Option A gives a "command not found" error
/usr/local/bin/oci setup config
```
or
```bash
# OPTION A: Standard upload command. Replace placeholder values with your real data.
oci os object put -bn <bucket-name> --file <file-name> --namespace YOUR_NAMESPACE_HERE

# OPTION B: Use this absolute path upload ONLY if Option A failed with "command not found"
/usr/local/bin/oci os object put -bn <bucket-name> --file <file-name> --namespace YOUR_NAMESPACE_HERE
```

Verify the CLI configuration is working by retrieving your Object Storage namespace.

```bash
# OPTION A: Run this to test your connection and find your account namespace
oci os ns get

# OPTION B: Use this absolute path ONLY if Option A failed with "command not found"
/usr/local/bin/oci os ns get

```

<img width="935" height="610" alt="image" src="https://github.com/user-attachments/assets/663d2b52-d451-4a28-9906-1128375656d4" />
<img width="1084" height="489" alt="image" src="https://github.com/user-attachments/assets/6b791c36-02b7-4db5-ae8a-23bec8203bb7" />
<img width="1216" height="532" alt="image" src="https://github.com/user-attachments/assets/ee771689-a91a-48e2-9d3b-d3b0e301fe7a" />


* **step 4:** Generate an API signing key and upload the public key to your user profile in the OCI Console.
<img width="916" height="509" alt="Untitled design" src="https://github.com/user-attachments/assets/e6904d06-10f4-486c-8f53-91257499769b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a3288ea8-03a1-4762-ab0f-fa106c6b8841" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3fc8aa2d-14f4-4fa6-b552-f29a7300cfab" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/28f46039-4a73-4554-8ba7-5c593888b6b9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a9951734-318f-4604-a214-c7c6cbd9ac56" />


* **step 5:** Upload your .tar file to the specific bucket using the object put command.
```
/usr/local/bin/oci os object put -bn <bucket-name> --file scripts20260506.tar
```
<img width="933" height="511" alt="image" src="https://github.com/user-attachments/assets/e9fa4ee5-f248-483c-8f53-95e89bba943a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1728a298-437d-4717-8cd7-5ce709b36994" />






