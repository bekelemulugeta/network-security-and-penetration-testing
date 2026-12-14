# Findings

## Finding 1: WordPress Pre-Auth Remote Code Execution

| | |
|---|---|
| **CVEs** | CVE-2026-63030 (route confusion), CVE-2026-60137 (blind SQL injection) |
| **CVSS** | CVE-2026-63030: 9.8 Critical, `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` · CVE-2026-60137: 5.9 Medium standalone, `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N`; escalates to Critical when chained |
| **Host** | Ubuntu Server, Docker-hosted WordPress `6.9.4-php8.2-apache` (Internal Corporate LAN, `192.168.30.22`) |
| **Access gained** | Remote code execution as `www-data` |

**Description.** The target WordPress install was deliberately pinned to version 6.9.4
(automatic core updates disabled), vulnerable to a two-stage unauthenticated chain:
CVE-2026-63030 (a route-confusion flaw reaching internal/administrative code paths
without authentication) combined with CVE-2026-60137 (a blind SQL injection that, once
reachable, allows a UNION-based primitive sufficient to forge a valid admin session).
A public proof-of-concept tool automates the chain: it confirms the route-confusion
bug, exploits the SQLi to create a rogue administrator account via WordPress's
oEmbed/loopback mechanism, logs in, and uploads a PHP file as a "plugin" to obtain a
webshell.

**Impact.** Full unauthenticated RCE against a web server on the Internal Corporate
LAN, exposed through a deliberate pfSense pass rule, no credentials or user
interaction required.

**Remediation.** Update WordPress core and all plugins; restrict direct internet
exposure of admin-capable endpoints behind a WAF; monitor for unexpected administrator
account creation.

---

## Finding 2: Linux Kernel Local Privilege Escalation ("Copy Fail")

| | |
|---|---|
| **CVE** | CVE-2026-31431 |
| **CVSS** | 7.8 High, `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` (Nessus / USN-8279-1). Also listed in the CISA Known Exploited Vulnerabilities (KEV) catalogue (2026-05-15). |
| **Host** | Ubuntu, kernel `5.15.0-177-generic` (fixed in `5.15.0-179.189`) |
| **Access gained** | Local privilege escalation to `root` |

**Description.** A logic flaw in the Linux kernel's `algif_aead` (AF_ALG crypto
user-space API) subsystem allows a local, low-privileged user to escalate to root.
The running kernel was confirmed vulnerable via Nessus's identification of the USN
patch bundle and direct version inspection.

**Reproduction note; locality requirement.** This exploit requires local code
execution. It did not function correctly when invoked indirectly through the remote
`www-data` webshell from Finding 1 (the constrained webshell environment lacked the
behaviour the exploit depends on), so it was instead run from a separate, local,
low-privileged session on the same host; treated as an independent finding from
Finding 1 since it demonstrates a distinct vulnerability class and access vector.

**Impact.** Complete compromise of the host; any local unprivileged account can
escalate to full root control.

**Remediation.** Apply the Ubuntu kernel security update in USN-8279-1
(`5.15.0-179.189` or later) without delay given its CISA KEV status.

---

## Finding 3: Insufficient Network Segmentation / Successful Lateral Movement

| | |
|---|---|
| **Severity** | High (qualitative) |
| **Hosts** | Ubuntu `192.168.30.22` (pivot host) → Windows Server `192.168.20.10` (secure segment) |
| **Access demonstrated** | Network reachability (SMB, port 445) to a segment the attacker's own host could not reach directly |

**Description.** The perimeter firewall (pfSense) and routing policy were configured
to block the external attacker (Kali) from directly reaching the secure network
(`192.168.20.0/24`). The compromised Ubuntu host; which has a legitimate
OSPF-advertised route to that secure network; was used as a pivot to reach it anyway,
demonstrating that compromising any single internally-routable host is sufficient to
defeat perimeter-only segmentation.

**Method.** A reverse SOCKS tunnel was established with **chisel**: a chisel server
ran on Kali, and the client binary was transferred to the Ubuntu host and executed
through the Finding 1 webshell, backgrounded so it would persist beyond the single
HTTP request/response of the webshell. Kali's **proxychains** was configured to route
traffic through the resulting SOCKS listener.

The pivot was only possible because pfSense permits Internal Corporate LAN→WAN
egress for the Ubuntu host; the reverse-connection design was chosen specifically
to exploit that asymmetry, rather than attempting a forward connection into a
segment with no inbound allow rule.

**Evidence summary** (full commands in [`appendix/command-log.md`](../appendix/command-log.md)):
- Negative control: direct ping/`nc` from Kali to `192.168.20.10`; 100% loss / timed out.
- Positive: `nc`/`smbclient` through the chisel/proxychains tunnel; port 445 open,
  anonymous SMB login successful.
- An initial nmap scan through the tunnel returned false "filtered" results for all
  ports due to proxy-timing/parallelism, not a real block, resolved by tuning scan
  parallelism and delay.
- ICMP (ping) cannot be relayed through a SOCKS proxy by protocol design (SOCKS only
  relays TCP and limited UDP); TCP-based tools were used for all "through the tunnel"
  evidence instead.

**Impact.** A single compromised internal (Internal Corporate LAN) host is
sufficient to bypass the perimeter firewall's segmentation policy entirely.

**Remediation.** Segmentation should not rely solely on perimeter policy; add
internal firewalling/micro-segmentation between internal hosts and the secure
network, and alert on outbound tunnelling tool signatures (chisel, etc.).

---

## Finding 4: Weak Credential Exposed via Shadow File Disclosure

| | |
|---|---|
| **Severity** | High (qualitative) |
| **Host** | Ubuntu, `192.168.30.22` |
| **Access gained** | Plaintext password for the `ubuntu` local account |

**Description.** Using root access from Finding 2, `/etc/shadow` was read in full,
exposing SHA-512crypt (`$6$`) password hashes for all local accounts. The `ubuntu`
account's hash was extracted and cracked offline with **John the Ripper** against
the `rockyou.txt` wordlist, recovering the password `123456` in under one second.

**Impact.** A trivially weak password on a privileged local account means this
account would likely have been compromised via online brute-force in a real
deployment, independent of the kernel exploit.

**Remediation.** Enforce a password policy with minimum complexity and a
known-breached-password blocklist; apply the Finding 2 kernel patch so `/etc/shadow`
cannot be trivially read by a local unprivileged user in the first place.
