# How route table works
```
Packet wants to go to: 8.8.8.8 (Google)
                    │
                    ▼
              ROUTE TABLE
                    │
        ┌───────────┴───────────┐
        │                       │
   Matches 10.0.0.0/16?     Matches 0.0.0.0/0?
        NO                       YES
        │                       │
        ▼                       ▼
   Stay inside VCN         Send to Internet Gateway
        │                       │
        ▼                       ▼
   Direct delivery         Exit to internet
```
***Route table decides whether traffic stays inside the VCN or goes out through a specific gateway (IGW, NAT, LPG, etc.) based on the destination IP address.***

***If you don't add a route table to a subnet, the subnet automatically uses the VCN's default route table, which only has the local route and no internet gateway rule, so instances cannot access the internet.***


# Steps to create custom route table

* **step 1:** click Virtual cloud networks, select your VCN, and open Route Tables.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/47e5b468-1ed7-4a04-856f-9dfebaff2b15" />

* **step 2:** Click Create Route Table to start the configuration and Click + Additional Route Rule to add a new network path.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dbdf8e9a-3518-4a61-a503-4864b580e338" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9d86a035-e276-4eb9-be86-22f09eda646a" />

***If gateway CIDR has a specific IP, only traffic destined to that exact IP address goes through the gateway. All other internet traffic is dropped because there is no default 0.0.0.0/0 route to catch them.***

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/882da1b7-553b-445e-94f2-c24d49c8da01" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0655eb85-d5db-455d-9d43-1ebc54cf2f9d" />


* **step 3:** Click Subnets on the left side of your VCN page and select the specific subnet you want to change.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/65911881-3105-4db4-961d-19d314dc270d" />

* **step 4:** Click Edit at the top of the subnet screen and select your new custom table from the Route Table dropdown.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d6c6d484-e592-4037-af0b-f9c4a3321240" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/86d69f59-1650-4a2e-a5de-84cbe6dce250" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8f3e68b6-9245-491b-98c1-2351035bc626" />

