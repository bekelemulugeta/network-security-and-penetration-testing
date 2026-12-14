# Network Security and Penetration Testing

A self-built, segmented network lab (GNS3 + pfSense + VirtualBox) used to demonstrate a full, CVE-based
penetration test: unauthenticated remote code execution, local privilege escalation, network pivoting
across a segmented perimeter, and post-exploitation credential harvesting.

Built as the "own-lab" component of a university Continuous Assessment on network penetration testing,
and republished here as a portfolio piece documenting the infrastructure, methodology, and command-level
evidence.

![Network topology](docs/topology-diagram.png)

## Summary

| | |
|---|---|
| **Perimeter firewall** | pfSense (stateful filtering, NAT, logging) |
| **Routing** | OSPF across 4 Cisco 7200 routers (R1, R2, R4, R6) |
| **Target host** | Ubuntu Server, Docker-hosted WordPress 6.9.4 (Internal Corporate LAN, `192.168.30.22`) |
| **Pivot destination** | Windows Server 2025, Active Directory (secure segment, `192.168.20.10`) |
| **Attacker host** | Kali Linux, dual-homed (lab interface + NAT internet interface) |

## Attack chain

```
Kali (external, unauthenticated)
  │
  ▼ CVE-2026-63030 + CVE-2026-60137  (WordPress pre-auth RCE chain)
Ubuntu / WordPress  ──►  www-data shell
  │
  ▼ CVE-2026-31431 "Copy Fail"  (Linux kernel local privilege escalation)
Ubuntu  ──►  root
  │
  ├─► /etc/shadow dumped → John the Ripper → weak password cracked instantly
  │
  ▼ chisel reverse SOCKS tunnel + proxychains  (lateral movement)
Windows Server secure segment (192.168.20.10)  ──►  reachable via pivot only,
                                                     blocked to Kali directly
```

## Findings

| # | Finding | CVE(s) | CVSS |
|---|---|---|---|
| 1 | WordPress pre-auth RCE chain | CVE-2026-63030, CVE-2026-60137 | 9.8 Critical (chained) |
| 2 | Linux kernel local privilege escalation ("Copy Fail") | CVE-2026-31431 | 7.8 High (CISA KEV-listed) |
| 3 | Insufficient internal network segmentation (lateral movement) | N/A | High (qualitative) |
| 4 | Weak local account password | N/A | High (qualitative) |

Full details, CVSS vectors, impact and remediation for each finding are in
[`docs/findings.md`](docs/findings.md).

## Repository structure

```
.
├── README.md                     this file
├── docs/
│   ├── topology-diagram.png      network diagram
│   ├── methodology.md            PTES-based methodology and risk rating approach
│   ├── findings.md               full findings writeup with CVSS detail
│   └── tools.md                  tools used, one per testing phase
├── infra/
│   ├── gns3/                     GNS3 topology notes (node list, addressing plan)
│   ├── pfsense/                  firewall rule logic and routing notes
│   ├── routing/                  per-router OSPF config + pfSense static routes
│   └── docker-wordpress/         docker-compose.yml for the vulnerable target
└── appendix/
    └── command-log.md            full step-by-step command/output log, no screenshots
```

## Why this lab

Most student pentest labs are flat networks against a single pre-built vulnerable VM
(e.g. Metasploitable). This build instead uses a real stateful firewall (pfSense) with
its own routing and logging, dynamic OSPF routing across four routers, and genuine
network segmentation, so that "lateral movement" and "segmentation bypass" are real,
demonstrable network-layer events, not just a narrative device.

Deliberately out of scope: Active Directory misconfiguration attacks (Kerberoasting,
AS-REP roasting) were investigated and set aside, since abusing a protocol design
choice is not the same as exploiting a disclosed vulnerability: see
[`docs/methodology.md`](docs/methodology.md) for the full reasoning and the other
candidate CVEs that were tried and rejected.

## Disclaimer

This lab runs entirely on private, self-hosted infrastructure. All testing was performed
against systems I own and built. No public PoC code is redistributed in this repository -
the Appendix links to the original tool repositories instead.
