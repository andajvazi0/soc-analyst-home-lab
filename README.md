# SOC Analyst Home Lab: Detecting Network Scans

## Goal
Create network activity in my own virtual lab, capture it with Wireshark, and understand what a SOC analyst would see.

**Status:** in progress. Ping and host discovery are done.

## Lab setup
VirtualBox with a Host-only network, so the lab traffic stays inside my computer.

| Machine | Role | IP address |
|---|---|---|
| Kali Linux | Attacker and analyst | 192.168.56.102 |
| CentOS Stream 9 | Target | 192.168.56.101 |

**Tools:** ping, Nmap, Wireshark

> I only scan machines that I own. Scanning other networks without permission can be illegal.

## Step 1: Ping (normal traffic)
```bash
ping -c 4 192.168.56.101
```
Wireshark filter: `icmp`

**Result:** Kali sent 4 ICMP echo requests and CentOS answered with 4 replies.

![Ping in Wireshark](screenshots/01-ping.png)

## Step 2: Host discovery
```bash
sudo nmap -sn 192.168.56.0/24
```
**Result:** 4 hosts were up.

| IP address | Device |
|---|---|
| 192.168.56.1 | My Windows host |
| 192.168.56.100 | VirtualBox DHCP server |
| 192.168.56.101 | CentOS target |
| 192.168.56.102 | Kali |

![Nmap host discovery](screenshots/02-nmap-discovery.png)

## Step 3: What the analyst sees
Wireshark filter: `arp`

Kali sent many ARP requests ("Who has 192.168.56.x?") in a few seconds to find devices. A normal computer usually asks only for the few addresses it needs, so this pattern can be a sign of a network scan.

![ARP requests in Wireshark](screenshots/02-wireshark-arp.png)

## What I learned
- Wireshark only records traffic while the capture is running, so I start it before running a command.
- On a local network, Nmap host discovery uses ARP.

## Next steps
- [ ] Port scan with `nmap -sS`
- [ ] Compare it with `nmap -sT`
- [ ] Service detection with `nmap -sV`
- [ ] Firewall and log analysis
- [ ] Incident report
