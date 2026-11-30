
# Lab 01: Home Cybersecurity Lab Setup

## Objective
Build a virtual cybersecurity lab for hands-on
SOC analyst training and security monitoring.

## Tools and Technologies
- macOS (Apple Silicon)
- UTM Virtualization
- Ubuntu Server ARM64
- Linux CLI
- OpenSSH
- Journalctl

## Tasks Performed
- Configured a Linux virtual machine
- Updated operating system packages
- Identified network interfaces and IP addresses
- Analyzed routing information
- Tested network connectivity
- Identified listening ports
- Monitored SSH authentication logs

## Commands and Purpose

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh the available package information. |
| `sudo apt upgrade -y` | Install available software and security updates. |
| `sudo apt install net-tools curl dnsutils tcpdump openssh-server -y` | Install essential networking and security tools. |
| `hostname` | Identify the system hostname. |
| `whoami` | Identify the currently logged-in user. |
| `uname -a` | Display kernel version and system architecture. |
| `ip addr show` | Identify network interfaces, IP addresses, and subnet information. |
| `ip route` | Identify the default gateway and network routes. |
| `ping -c 4 192.168.64.1` | Test connectivity with the default gateway. |
| `ping -c 4 8.8.8.8` | Test connectivity to an external IP address. |
| `nslookup example.com` | Verify DNS resolution. |
| `sudo ss -tulnp` | Identify listening ports, protocols, and associated processes. |
| `sudo journalctl -u ssh -n 20` | Review the latest 20 SSH service log entries. |
| `sudo journalctl -u ssh -f` | Monitor SSH authentication events in real time. |
| `ssh your_username@your_vm_ip` | Establish a remote SSH connection and generate authentication logs. |
| `Ctrl+C` | Stop real-time log monitoring. |

## Security Findings
Document actual observations from the lab here.

## Screenshots
Add screenshots of commands and actual outputs.

## Skills Demonstrated
- Linux System Administration
- Network Fundamentals
- Security Log Analysis
- Network Troubleshooting
- Security Monitoring

## Conclusion
Summarize the actual lab results and lessons learned.
