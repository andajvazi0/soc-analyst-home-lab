SOC Analyst Home Lab: Detecting Network Scans
Goal
Create network activity in my own virtual lab, capture it with Wireshark, and understand what a SOC analyst would see.
Status: in progress. Ping, host discovery, port scanning, and firewall/log analysis are done. Only the final incident report is left.
Lab setup
VirtualBox with a Host-only network, so the lab traffic stays inside my computer.
Machine	Role	IP address
Kali Linux	Attacker and analyst	192.168.56.102
CentOS Stream 9	Target	192.168.56.101
Tools: ping, Nmap, Wireshark
> I only scan machines that I own. Scanning other networks without permission can be illegal.
Step 1: Ping (normal traffic)
```bash
ping -c 4 192.168.56.101
```
Wireshark filter: `icmp`
Result: Kali sent 4 ICMP echo requests and CentOS answered with 4 replies.
![Ping in Wireshark](screenshots/01-ping.png)
Step 2: Host discovery
```bash
sudo nmap -sn 192.168.56.0/24
```
Result: 4 hosts were up.
IP address	Device
192.168.56.1	My Windows host
192.168.56.100	VirtualBox DHCP server
192.168.56.101	CentOS target
192.168.56.102	Kali
![Nmap host discovery](screenshots/02-nmap-discovery.png)
Step 3: What the analyst sees
Wireshark filter: `arp`
Kali sent many ARP requests ("Who has 192.168.56.x?") in a few seconds to find devices. A normal computer usually asks only for the few addresses it needs, so this pattern can be a sign of a network scan.
![ARP requests in Wireshark](screenshots/02-wireshark-arp.png)
Step 4: SYN scan (`-sS`)
```bash
sudo nmap -sS 192.168.56.101 -oN syn-scan.txt
```
Result:
Port	State	Service
22/tcp	open	ssh
9090/tcp	closed	zeus-admin
(988 ports)	filtered	blocked by CentOS's firewall
Scan took 5.09 seconds. In Wireshark, each attempt is just `SYN` from Kali, then either `SYN, ACK` (open) or `RST, ACK` (closed) from CentOS. The connection is never completed, which is why this is called a "stealth" scan.
![Nmap SYN scan](screenshots/03-nmap-syn-scan.png)
![SYN scan in Wireshark](screenshots/03-wireshark-syn-scan.png)
Step 5: Connect scan (`-sT`)
```bash
nmap -sT 192.168.56.101 -oN connect-scan.txt
```
Result: same ports (22 open, 9090 closed), but it took 83.91 seconds — much slower than `-sS`.
In Wireshark, port 22 shows the full three-way handshake, followed by a reset:
```
SYN → SYN, ACK → ACK → RST, ACK
```
A real connection is completed, so this type of scan is easier for the target to log.
![Nmap connect scan](screenshots/04-nmap-connect-scan.png)
![Connect scan in Wireshark](screenshots/04-wireshark-connect-scan.png)
Step 6: Service and version detection (`-sV`)
```bash
sudo nmap -sV -p 22 192.168.56.101 -oN service-scan.txt
```
Result: `22/tcp open ssh OpenSSH 9.9 (protocol 2.0)`
Nmap finds this by reading the "banner" the service sends before encryption starts. Following the TCP stream in Wireshark shows it in plain text: `SSH-2.0-OpenSSH_9.9`.
![Nmap service scan](screenshots/05-nmap-service-scan.png)
![SSH banner in Wireshark](screenshots/05-wireshark-ssh-banner.png)
Step 7: Firewall before and after
CentOS uses `firewalld`. Before any changes, it allowed `cockpit`, `dhcpv6-client`, and `ssh`:
```bash
sudo firewall-cmd --list-all
```
I restricted it to only SSH:
```bash
sudo firewall-cmd --remove-service=cockpit --permanent
sudo firewall-cmd --remove-service=dhcpv6-client --permanent
sudo firewall-cmd --reload
```
![Firewalld restricted to SSH only](screenshots/06-firewalld-restricted.png)
Then I scanned again with `nmap -sS`:
Port	Before	After
22/tcp	open	open
9090/tcp	closed	filtered
Port 9090 (`cockpit`) went from "closed" (the firewall allowed it, but nothing was listening) to "filtered" (the firewall now blocks it entirely). 10 ports were marked "admin-prohibited" by Nmap.
![Nmap scan after firewall change](screenshots/06-nmap-after-firewall.png)
In Wireshark, each blocked port produced an ICMP "Destination unreachable (Communication administratively filtered)" reply — proof the firewall is actively rejecting, not just ignoring, the traffic.
![ICMP rejections in Wireshark](screenshots/06-wireshark-after-firewall.png)
Step 8: Reading the firewall logs
I turned on logging for blocked connections:
```bash
sudo firewall-cmd --set-log-denied=all
```
Then checked the kernel log for the rejections:
```bash
sudo journalctl -k --since "10 minutes ago" | grep -i "REJECT"
```
![Firewalld REJECT log entries](screenshots/07-firewalld-logs.png)
Counting which ports were hit most:
```bash
sudo journalctl -k --since "10 minutes ago" | grep -i "REJECT" | grep -o "DPT=[0-9]*" | sort | uniq -c | sort -nr
```
Each scanned port showed up twice in the log, matching Nmap's retry behavior.
![Rejected ports, counted](screenshots/07-firewalld-top-ports.png)
Incident report
Title: Port scan detected against CentOS target
Source: 192.168.56.102 (Kali)
Target: 192.168.56.101 (CentOS Stream 9)
Summary: The source host performed host discovery (ARP sweep), followed by SYN, connect, and service-version scans against the target. Port 22 (SSH, OpenSSH 9.9) was found open; all other scanned ports were filtered or rejected by the host firewall (`firewalld`).
Timeline:
Step	Activity	Evidence
1	ARP sweep discovers 4 hosts on the subnet	`02-wireshark-arp.png`
2	SYN scan (5s) finds port 22 open, 9090 closed, rest filtered	`03-wireshark-syn-scan.png`
3	Connect scan (84s) confirms the same ports with a full handshake	`04-wireshark-connect-scan.png`
4	Service scan identifies OpenSSH 9.9 via plaintext banner	`05-wireshark-ssh-banner.png`
5	After firewall hardening, port 9090 becomes filtered; 10 ports rejected	`06-wireshark-after-firewall.png`, `07-firewalld-logs.png`
Severity: Low. Only SSH is exposed, running a current version, and the firewall actively rejects all other probes with logging enabled.
Recommendation: Keep `firewalld` restricted to only the services actually needed (SSH here), keep logging on for denied connections, and monitor for repeated SYN scans from a single source as an early warning sign.
What I learned
Wireshark only records traffic while the capture is running, so I start it before running a command.
On a local network, Nmap host discovery uses ARP.
A SYN scan (`-sS`) never completes the handshake, so it's faster and quieter than a connect scan (`-sT`), which completes it and is easier to detect.
A service's version can leak in plain text before a connection is encrypted (the SSH banner).
A firewall can hide a port completely ("filtered") instead of saying nothing's there ("closed"), and can log every attempt it blocks.
