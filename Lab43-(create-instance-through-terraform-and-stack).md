# Create Api Token for user

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/900916ff-ea6a-4d7c-a55b-dfae4cdc3538" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1df15c04-101d-40da-9c56-e5fb2e2b9436" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/941a2f2d-b04c-42fc-b8c7-9403419cb0e2" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/321535b8-591b-4960-8a3e-9948b1b80aba" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/839ef7d7-4bd0-464d-80ba-7807609f6aac" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/576c6bd4-3197-49f9-9cab-8fd4c720c5a9" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e446e449-a466-463c-879d-a87b789d1424" />

---

# Creating Terraform  script for instance

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bcf6efa6-135e-446e-9897-828268012568" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a33104d0-bf44-4e19-9993-997e15453447" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/be254dbf-2442-40a5-b836-dbedb4dfa62f" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7a1160ab-e536-438a-a1e7-bf30cdb32212" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b424dda0-428f-4a4c-93e1-00663207e6cb" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e85c06d2-6bf9-40fb-b64c-af1dfdb6bced" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7bd5f86f-31c8-4e02-b0f8-b281c6c31301" />



---


# Run instance using terraform script from OCI cli

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c02ce10f-b4ae-49d1-b5f7-82cc904ed46a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/70e428c2-f362-4080-8ef0-a92689daf8cf" />

*copy paste the downloaded terraform script in the cli vscode*

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/81a024a5-e3d8-49b8-a724-3adc7df222d3" />

*modify the script by adding the provider details in it means the api token*

```
provider "oci" {
  
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
  user_ocid        = "ocid1.user.oc1..aaaaaaaacb7wiea2dkt6ao5lxpqyniwlxvuckblhfy5eela7lzhdmqlukkha"
  fingerprint      = "57:5a:6e:54:79:10:42:bf:56:3b:36:18:c3:9c:d8:71"
  private_key_path = "/path/to/your/private/keyfile.pem"
  region           = "eu-frankfurt-1"
  
}
```

<img width="966" height="612" alt="image" src="https://github.com/user-attachments/assets/a5b1326b-c805-490f-bdc6-704369cbd6b7" />











