# Tools Used

| Tool | Purpose |
|---|---|
| GNS3 | Network simulation platform hosting the routers, switches and firewall, integrating the VirtualBox VMs into one topology |
| VirtualBox | Hypervisor running the Kali, Ubuntu/WordPress and Windows Server VMs |
| pfSense | Perimeter firewall providing stateful filtering, NAT and routing between the external/WAN segment and the internal routed network |
| Cisco 7200 routers (R1, R2, R4, R6) | Real GNS3 router appliances providing OSPF dynamic routing between network segments, carrying all inter-segment and pivot traffic |
| Nessus | Vulnerability scanning of lab hosts; used to identify the Ubuntu kernel USN patch bundle and to triage findings |
| wp2shell | Public proof-of-concept chaining CVE-2026-63030 and CVE-2026-60137 for unauthenticated RCE against WordPress |
| Copy Fail PoC (CVE-2026-31431) | Public proof-of-concept exploiting a Linux kernel `algif_aead` logic flaw for local privilege escalation to root |
| chisel | Lightweight TCP/UDP tunnelling tool, used to establish a reverse SOCKS proxy from the compromised Ubuntu host back to Kali |
| proxychains | Forced attacker-side traffic from standard tools (nc, smbclient, nmap) through the chisel SOCKS tunnel |
| nmap | Port scanning, both directly (negative-test evidence) and through the tunnel (positive-test evidence) |
| smbclient | Confirmed SMB (port 445) open and permitted anonymous login on the Windows Server through the pivot |
| John the Ripper | Offline password cracking of the harvested `/etc/shadow` hash against `rockyou.txt` |
| Docker / Docker Compose | Deployment of the pinned, intentionally-vulnerable WordPress + MariaDB target stack |

## Tool-to-finding matrix

| Tool | Finding 1 (RCE) | Finding 2 (LPE) | Finding 3 (Pivot) | Finding 4 (Creds) |
|---|:---:|:---:|:---:|:---:|
| Nessus | ✓ | ✓ | | |
| wp2shell | ✓ | | | |
| Copy Fail PoC | | ✓ | | |
| chisel | | | ✓ | |
| proxychains | | | ✓ | |
| nmap | | | ✓ | |
| smbclient | | | ✓ | |
| John the Ripper | | | | ✓ |
