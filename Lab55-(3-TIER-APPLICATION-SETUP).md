# setting up loadbalancer

**step 1:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2f74417e-3764-4e35-9032-17d838d16148" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/679f7875-5a1a-4f53-b70e-9b11bc9c8bfe" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/afcb4b95-aca4-4643-80e4-c9e0965a0dbe" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9a20cf2b-9792-4164-8d8c-3b3e7ade72af" />


**step 2:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6617a3b3-575a-46fd-a77f-ec71551dfd27" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5d5b63e8-cc60-4e0c-ab53-5e414d5e5a56" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d92a7980-44c9-4385-8aed-ae74c49f014b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/547b35fb-dd90-4f93-af9f-31f702a352cf" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f765eba2-1e11-4f9b-99ed-1912b1f3ec5b" />


**step 3:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ca4ab323-0b6a-4afe-8935-f9a11ca50c12" />

The OCI Load Balancer is a separate, fully managed PaaS service where the Listener sits at the front to capture incoming internet traffic. We must specify a particular port for the Listener to use; this port is completely independent and does not depend on the backend server ports. The Listener will simply receive traffic on its designated port and automatically transfer it to the specific port configured for the backend app servers.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6e067b20-b26b-4b92-8adc-3baa912b1f6c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0f66d5c2-39a1-494e-8bea-533ba6ef3cbd" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c4bb5aa8-bb75-4de5-9dbf-900c4d6710a5" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bd3cfda0-43b0-4b11-99d0-9a55680a3fb7" />


# setting up hub


**step 1:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/13daa396-1d45-4474-a547-fbb149aec385" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/77c3159b-3a5c-465f-ac01-559e0a24b61e" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/339270ac-6ad2-40c8-a6a1-8532c518f858" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4e28418c-4ff3-4c9a-b835-1234960afa62" />


**step 2:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ef81f011-208e-480b-ab84-8c91465dae01" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2e87a2b5-34ad-4e0f-ac79-ec4b3c37fd2b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/47f25226-2679-4f0a-afd5-54e64d35e279" />




# setting up spoke


**step 1:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d4136563-c585-4475-930a-b5ab40b1d50d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1146d6f5-fe72-4cfa-b85e-d74d70e3ffec" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/04eeb975-0969-498d-a71d-888aa81beb06" />


**step 2:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3bec13d6-999a-416d-9ae0-d43e652909f3" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/27da5dc7-733d-4d46-9839-bf5898fd598e" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ecd82875-8527-45dd-a14b-e847caee3b63" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6041a2cb-013d-4f5c-87ce-f1ffaca37e56" />



**step 3:-**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3ffa9edc-098a-4b63-bd40-bb13e0e53eae" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/89e0df88-a472-4d70-a0ff-13f4d738d829" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/89346a52-0b73-488b-a7fa-d185fb191de0" />

Same-VCN traffic is handled automatically by OCI's local routing, so no custom route rule is required between the Web, App, and DB subnets.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5a179002-0a13-4105-a2bb-a46b079223df" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ea6ce11c-f0e2-437e-9526-e1c630ec8462" />



# troubleshooting loadbalancer

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e987f47c-99ce-4a4b-9b12-9da1b351e498" />


**step 1:-** checking instances are running or stop

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/098b2fd8-bb0b-4d54-b6a1-65c1faad1bae" />


**step 2:-** Check whether the OS firewall allows inbound TCP traffic on port 80 on the backend server.

**web vm**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2f8df9d3-9bd1-4310-9f9a-0fcac5631801" />
<img width="1366" height="768" alt="Screenshot from 2026-09-14 01-43-28" src="https://github.com/user-attachments/assets/a177d950-5d12-481f-bf24-87005c7c00c3" />

**app vm**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e90b5508-049f-4ffa-b80c-057514b3702d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/de1ab62b-5077-464f-9854-7f82dba1b33b" />


**step 3:-** checking backend port 80 is listening or not

<img width="663" height="224" alt="image" src="https://github.com/user-attachments/assets/e0b4e4ca-d582-4fb2-8af0-9c08690d0246" />

The application is not running on port 80, which is why the Load Balancer health check is failing.

Installing Apache and starting it will make port 80 listening, which will satisfy the Load Balancer health check.

Ensure the web server (HTTPD/Apache) and the application are running and that the application is accessible on port 80 for the Load Balancer health check.

<img width="663" height="224" alt="image" src="https://github.com/user-attachments/assets/59b34fac-c173-42d8-ab18-10a833356ade" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/511c9bdb-00f2-45f3-a292-4b018ee38e8c" />
<img width="1365" height="426" alt="image" src="https://github.com/user-attachments/assets/d7233c2a-d302-46de-ba8f-9a492b5d2774" />

By default, Apache has directory listing turned off for security reasons. When a request comes in for / and no index file is present, Apache looks for a file to display, fails to find one, and blocks access with a 403 Forbidden error.

To fix this and get a 200 OK response for your health check, ensure your static website files (including your index.html) are copied back into the directory.
**step 3:-**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/63fd9528-edcf-436c-bda6-1ca77a83e0e8" />

 
# access through lb ip

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dcdd2e1c-5080-490c-a49b-4f895d6f2b29" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bf6b11e0-d8ce-4afc-abfa-a1c9dc9d695e" />



