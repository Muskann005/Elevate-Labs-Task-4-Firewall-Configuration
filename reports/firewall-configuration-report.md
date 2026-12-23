# Task 4 – Firewall Configuration and Testing

## 1. Objective
Configure and test a host-based firewall using UFW (Uncomplicated Firewall) in Kali Linux.

## 2. Environment
- Operating System: Kali Linux
- Firewall: UFW
- Virtualization: VMware Workstation
- Network Mode: NAT
- Kali IP Address: 192.168.201.129
- Windows Host IP Address: 192.168.201.1

## 3. Initial Firewall Status
UFW was initially inactive, with no existing UFW rules.

## 4. Configuration

UFW was installed using:
- sudo apt update
- sudo apt install ufw -y

SSH traffic was allowed:
- sudo ufw allow 22/tcp

Telnet traffic was blocked:
- sudo ufw deny 23/tcp

The firewall was enabled and verified using:
- sudo ufw enable
- sudo ufw status numbered
- sudo ufw status verbose

## 5. Firewall Rules

| Port | Protocol | Direction | Action |
|---|---|---|---|
| 22 | TCP | Inbound | Allow |
| 23 | TCP | Inbound | Deny |

The rules applied to IPv4 and IPv6.

Default incoming policy: Deny.
Default outgoing policy: Allow.

## 6. Connectivity Testing

A temporary Netcat listener was started on Kali port 23.

The following command was executed from Windows PowerShell:

Test-NetConnection 192.168.201.129 -Port 23

Observed results:
- PingSucceeded: True
- TcpTestSucceeded: False

The Kali VM was reachable, but the TCP connection to port 23 failed while the UFW deny rule was active.

## 7. Cleanup and Restoration

After testing:
- The temporary Netcat listener was stopped.
- The port 23 deny rule was deleted.
- The port 22 allow rule was deleted.
- UFW was disabled.

Final verification:
sudo ufw status verbose

Final status: Inactive.

## 8. Conclusion

UFW was successfully configured to allow inbound SSH traffic on TCP port 22 and deny inbound Telnet traffic on TCP port 23. The Windows connectivity test confirmed that the TCP connection to port 23 failed while the deny rule was active. The original firewall state was restored after testing.
