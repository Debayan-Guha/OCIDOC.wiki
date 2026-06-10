# problem

You have just launched two Compute Instances (Instance A and Instance B) in the same OCI Virtual Cloud Network (VCN) Subnet. You have configured the Security Lists to allow all traffic (All protocols, All ports, CIDR 0.0.0.0/0) for testing.

**From Instance A, you run the following commands targeting Instance B:**
* ping <IP_of_Instance_B> -> Successful (Reply received), ***means server is UP***
* telnet <IP_of_Instance_B> PORT -> Fails (Connection refused or timeout), ***means either in that particular port App is not running or OS is blocking the the port by firewall.***

**Instance A**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/df3c597f-1fc6-488c-bdde-41c9a4531c9d" />


**Given that:**
* There is "No network issue" 
* The OCI Security Lists have explicit Ingress and Egress permissions allowing all traffic.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/86e9d75c-8123-4bf0-8fc4-43be4dcfcd5d" />
<img width="1209" height="500" alt="image" src="https://github.com/user-attachments/assets/6cdf5802-1456-4a7c-8e30-ba9084ec1c0c" />

* The local OS firewall on the server is active, but port 80 is explicitly enabled and allowed.
<img width="741" height="473" alt="image" src="https://github.com/user-attachments/assets/e904a7be-8a58-4be4-926d-3646bd898e4f" />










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






