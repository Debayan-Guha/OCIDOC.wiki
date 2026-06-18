OCI **Network Path Analyzer** is a diagnostic tool used to analyze and validate the connectivity path between a source and destination resource and identify where traffic is allowed or blocked.

**Purpose:** To troubleshoot connectivity issues.

| Feature | Telnet | OCI Network Path Analyzer |
|-----------|--------|---------------------------|
| Purpose | Performs an actual connection attempt to a specific port | Performs a logical analysis of the network path |
| Traffic | Sends real traffic | Does not send actual packets |
| Dependency | Requires the destination host and service to be running | Does not require the destination service to be running |
| What it Checks | Verifies whether a connection can be established | Checks route tables, NSGs, security lists, gateways, etc. |
| Problem Detection | Indicates whether the connection succeeds or fails | Identifies exactly where traffic would be blocked |
| Main Question Answered | **"Can I connect right now?"** | **"Should this connection be possible according to the network configuration?"** |
| Usage | Tests real-time connectivity | Troubleshoots and validates network configuration |
| Type of Analysis | Practical (live connection) | Theoretical (configuration-based) |

# Path analyze from public to private instance

**vms**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8cf13b92-0d2f-4327-9f92-0f2bf5478b6a" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c50a5894-7222-4a4f-834b-3c60ec68ae66" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/95c1482a-d173-4f08-ae7a-6ddd1f5c2526" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9cd00b2a-4f81-4470-97bc-b8da768ae5a0" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8e05ade2-53c5-44ce-af68-0cdc7e4aa439" />

**We checking connectivity through SSH, but the reason we specify only the destination port (22) and not the source port is because the source port is chosen dynamically by the client operating system.**

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9cb520a2-7333-4e4d-a1d6-3507ac872a74" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b96af584-ba19-4e2c-bbb6-1fe74f868eb6" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6112bbe2-21b0-4598-8d98-5e67992c5f9b" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/575f1748-fd6f-4846-98f9-e94eee5b4eea" />









