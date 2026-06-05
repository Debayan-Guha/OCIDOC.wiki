# Problem
The user was able to access the OCI instance until yesterday, but today the server is unreachable and login attempts are failing. A monthly health check report must be delivered within 30 minutes.

# Solution

## Phase 1: Initial Investigation

1. Identify Scope of Issue
   - Verify when the issue started
   - Determine if it's a sudden outage or deployment misconfiguration

2. Gather Network Information
   - Source IP (user's public IP)
   - Destination IP (OCI instance private/public IP)
   - Verify connection method: Public IP, Private IP via VPN, or Bastion Host

3. Verify Instance & Region Status
   - Instance state must be RUNNING (OCI Console → Compute → Instances)
   - Check OCI Region Health Dashboard for outages



## Phase 2: Connectivity Testing

4. Test Basic Network Connectivity (ICMP)
```
ping <instance-ip>
```
**Note:** If ping fails, ICMP may be blocked. Continue with port testing.

5. Test Port Connectivity (Layer 4)
```
telnet <instance-ip> <port>
```
**Examples:**
- SSH → 22
- HTTP → 80
- HTTPS → 443


## Phase 3: OCI Network Validation

6. Verify Security Lists & NSGs
   - Check ingress rules: Source IP allowed? Destination port allowed?
   - Check egress rules: Outbound traffic permitted?
   - Ensure source is user's public IP (for direct access) or bastion/VPN private IP

7. Verify Route Tables
   - For public subnet: 0.0.0.0/0 → Internet Gateway
   - For private subnet (via bastion): No default route to IGW needed


## Phase 4: Operating System Validation

8. Verify OS Firewall
```
# Check status
systemctl status firewalld

# List allowed services/ports
firewall-cmd --list-all

# List specific open ports
firewall-cmd --list-ports
```
**Note:** If firewall is active but port 22 is not listed, SSH will fail even with correct OCI rules.

9. Use Console Connection (If SSH completely fails)
   - OCI Console → Compute → Instance → Console Connection
   - Create console connection and use the SSH command provided
   - This works even if OS firewall or SSH service is broken

10. Verify SSH Service & Disk Space
```
sudo systemctl status sshd
sudo systemctl start sshd
df -h  # Check if disk is full
```

## Phase 5: Client-Side Validation

If all OCI and server checks pass, the issue is likely client-side.

**Common Client-Side Causes**

| Cause | Example |
| :--- | :--- |
| **Corporate firewall** | Blocks outbound SSH/port 22 |
| **Local PC firewall** | Windows Defender blocking |
| **VPN issues** | Split tunneling misconfigured |
| **ISP restrictions** | Blocks specific ports |
| **IP changed** | User's public IP changed (dynamic IP) |


# Troubleshooting Flow

```
Start
  │
  ▼
Phase 1: Instance RUNNING? ──No──▶ Start/Recreate instance
  │Yes
  ▼
Phase 2: Ping/Telnet succeeds? ──No──▶ Phase 3: Check SL/NSG/Route
  │Yes
  ▼
Phase 4: OS Firewall open? ──No──▶ Add port to firewalld
  │Yes
  ▼
Phase 5: Client-side issue? ──Yes──▶ Engage local IT team
  │No
  ▼
Escalate to OCI Support
```

