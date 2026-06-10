# problem

You have just launched two Compute Instances (Instance A and Instance B) in the same OCI Virtual Cloud Network (VCN) Subnet. You have configured the Security Lists to allow all traffic (All protocols, All ports, CIDR 0.0.0.0/0) for testing.

**From Instance A, you run the following commands targeting Instance B:**
* ping <IP_of_Instance_B> -> Successful (Reply received), ***means server is UP***
* telnet <IP_of_Instance_B> PORT -> Fails (Connection refused or timeout), ***means either in that particular port App is not running or OS is blocking the the port by firewall.***

**Given that:**
* There is "No network issue" (Layer 1-3 are functional).
* The OCI Firewall (Security List) is open aswellas the OS firewall is disable.

**Instance A**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/df3c597f-1fc6-488c-bdde-41c9a4531c9d" />







# solution


* **step 1:** Check Application Status on Instance B.
```
netstat -plan | grep -i 80
```
   * **netstat (Network Statistics) :** Its core function is to show exactly what network services are RUNNING and WAITING on the host, operating under the analogy: "I am an application, and I have claimed this port." It maps each active port to its specific process name and Process ID (PID).

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/32ad8bb2-4927-41f2-ad4d-6ef75d4432fe" />

***We can see that The application is not running.***
```
# install the application 
sudo dnf install httpd -y
```

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4aba3b95-0be9-4cb4-b295-9ad0c5f098d7" />

```
# start the application
sudo systemctl start httpd
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e852d6a8-28a9-4af4-a4b8-7d42ea82f8d7" />


**Instance A**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/07635834-6a53-4942-9d18-1aeb4d67e86b" />

**Now you can see that telnet is connecting successfully.**






