# How does OCI resolve conflicting routes?

OCI uses the Longest Prefix Match technique to resolve conflicting routes. When multiple route rules match the same destination, OCI selects the most specific route, meaning the route with the longest prefix.

For example, in our Route Table:
```
10.0.0.0/25 → hub_drg
0.0.0.0/0   → nat_gw
```
If the destination is 10.0.0.10, both routes technically match. However, 10.0.0.0/25 is more specific than 0.0.0.0/0, so OCI sends the traffic through the DRG.

For Internet traffic such as 8.8.8.8, the specific 10.0.0.0/25 route does not match, so OCI uses the default route:
```
8.8.8.8 → 0.0.0.0/0 → NAT Gateway
```


# spoke

<img width="909" height="487" alt="image" src="https://github.com/user-attachments/assets/e740fef9-d6be-43c0-a231-9349606b9302" />

**gateway**

<img width="1155" height="350" alt="image" src="https://github.com/user-attachments/assets/6107155d-3879-44a5-8904-dcf9df1cc189" />
<img width="1139" height="282" alt="image" src="https://github.com/user-attachments/assets/bed3cc09-a77b-4f9e-a31c-4187b43569ad" />

**route table**

<img width="1159" height="497" alt="image" src="https://github.com/user-attachments/assets/079a9636-9c48-4871-b985-58ef916778b7" />

**sl**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/36caedd9-7d93-472e-8c57-2eb05751ce26" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1c647749-529a-4367-89cd-b4283350520b" />





