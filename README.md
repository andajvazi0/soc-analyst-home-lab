# SOC Analyst Home Lab: Detecting Network Scans

## Goal
Create network activity in my own virtual lab, capture it with Wireshark, and understand what a SOC analyst would see.

**Status:** in progress. Ping, host discovery, and port scanning are done.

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

## Step 4: SYN scan (`-sS`)
```bash
sudo nmap -sS 192.168.56.101 -oN syn-scan.txt
```
**Result:**

| Port | State | Service |
|---|---|---|
| 22/tcp | open | ssh |
| 9090/tcp | closed | zeus-admin |
| (988 ports) | filtered | blocked by CentOS's firewall |

Scan took **5.09 seconds**. In Wireshark, each attempt is just `SYN` from Kali, then either `SYN, ACK` (open) or `RST, ACK` (closed) from CentOS. The connection is never completed, which is why this is called a "stealth" scan.

![Nmap SYN scan](screenshots/03-nmap-syn-scan.png)
![SYN scan in Wireshark](screenshots/03-wireshark-syn-scan.png)

## Step 5: Connect scan (`-sT`)
```bash
nmap -sT 192.168.56.101 -oN connect-scan.txt
```
**Result:** same ports (22 open, 9090 closed), but it took **83.91 seconds** — much slower than `-sS`.

In Wireshark, port 22 shows the full three-way handshake, followed by a reset:
```
SYN → SYN, ACK → ACK → RST, ACK
```
A real connection is completed, so this type of scan is easier for the target to log.

![Nmap connect scan](screenshots/04-nmap-connect-scan.png)
![Connect scan in Wireshark](screenshots/04-wireshark-connect-scan.png)

## Step 6: Service and version detection (`-sV`)
```bash
sudo nmap -sV -p 22 192.168.56.101 -oN service-scan.txt
```
**Result:** `22/tcp open ssh OpenSSH 9.9 (protocol 2.0)`

Nmap finds this by reading the "banner" the service sends before encryption starts. Following the TCP stream in Wireshark shows it in plain text: `SSH-2.0-OpenSSH_9.9`.

![Nmap service scan](screenshots/05-nmap-service-scan.png)
![SSH banner in Wireshark](screenshots/05-wireshark-ssh-banner.png)

## What I learned
- Wireshark only records traffic while the capture is running, so I start it before running a command.
- On a local network, Nmap host discovery uses ARP.
- A SYN scan (`-sS`) never completes the handshake, so it's faster and quieter than a connect scan (`-sT`), which completes it and is easier to detect.
- A service's version can leak in plain text before a connection is encrypted (the SSH banner).

## Next steps
- [ ] Firewall and log analysis
- [ ] Incident report
