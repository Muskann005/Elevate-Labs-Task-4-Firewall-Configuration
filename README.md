# Elevate Labs – Task 4: Firewall Configuration

## Objective
Configure and test a host-based firewall using UFW (Uncomplicated Firewall) on Kali Linux.

## Environment
- Operating System: Kali Linux
- Firewall: UFW
- Virtualization: VMware Workstation
- Network Mode: NAT
- Kali IP: 192.168.201.129
- Windows Host IP: 192.168.201.1

## Firewall Rules

| Port | Protocol | Direction | Action |
|---|---|---|---|
| 22 | TCP | Inbound | Allow |
| 23 | TCP | Inbound | Deny |

Default incoming traffic: Deny  
Default outgoing traffic: Allow

## Connectivity Test

Windows PowerShell command:

`Test-NetConnection 192.168.201.129 -Port 23`

Results:
- PingSucceeded: True
- TcpTestSucceeded: False

The Kali VM was reachable, but the TCP connection to port 23 failed while the deny rule was active.

## Screenshots
1. `screenshots/firewall-rules.png`
2. `screenshots/firewall-status-verbose.png`
3. `screenshots/port-23-test.png`

## Report
See `reports/firewall-configuration-report.md` for detailed configuration, testing and cleanup steps.

## Cleanup
Temporary firewall rules were removed and UFW was disabled, restoring its initial state.

## Conclusion
The practical demonstrated inbound firewall filtering using UFW and verified the Telnet port block from a Windows host.
