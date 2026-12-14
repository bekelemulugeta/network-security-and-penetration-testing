# Methodology

Testing followed the **Penetration Testing Execution Standard (PTES)** phases:

1. **Pre-engagement / scoping**: scope limited to the Ubuntu/WordPress host on the
   Internal Corporate LAN as the primary exploitation target, with the Windows Server
   used only as a pivot/segmentation test destination, not an exploitation target in
   its own right.
2. **Intelligence gathering / reconnaissance**: Nessus vulnerability scanning against the
   target hosts, identifying the Ubuntu kernel's USN patch bundle (USN-8279-1) and generic
   WordPress plugin/CGI findings.
3. **Threat modelling / vulnerability analysis**: mapping scan output and manual version
   checks to specific, recently-published CVEs with public proof-of-concept exploit code,
   explicitly verifying version/build numbers before treating a CVE as applicable.
4. **Exploitation**: running the two CVE-based attacks against the Ubuntu host.
5. **Post-exploitation**: credential harvesting and lateral movement / network-segmentation
   testing from the compromised host.
6. **Reporting**: this write-up, with command-level evidence in [`appendix/command-log.md`](../appendix/command-log.md).

## Risk rating approach

Each finding is rated using its official **CVSS v3.x base score** as published for the
relevant CVE, rather than a self-assigned score, so severity is independently verifiable.
Findings that are a *consequence* of exploitation rather than a CVE in their own right
(insufficient segmentation, weak password) are rated qualitatively using the same
CVSS-aligned criteria (confidentiality/integrity/availability impact, attack complexity,
privileges required).

## Evidence standard

A finding was only included if it could be tied to a specific, current CVE identifier
with a working public proof-of-concept, confirmed against the actual patch level of the
target. The negative result is as important as the positive one; for example, proving
Kali *cannot* reach the Windows Server directly before proving the pivot can.

## Candidate approaches researched and rejected

Recording what was tried and discarded is itself a methodology artifact:

- **Active Directory Kerberoasting / AS-REP roasting** against the Windows Server was
  tested successfully (a weak-password account was recovered via AS-REP roasting), but
  this abuses Kerberos protocol design and account misconfiguration, not a disclosed
  CVE; it does not satisfy "exploiting a recently disclosed vulnerability," so it was
  dropped as a primary finding. Kerberoasting itself was then attempted and failed (no
  SPN-registered accounts reachable via the available credential).
- **CVE-2024-40711** (Veeam Backup & Replication RCE); rejected: requires installing an
  unrelated, heavyweight third-party product, and the CVE is from 2024, undermining the
  "recently disclosed" framing.
- **CVE-2025-59287** (WSUS deserialization RCE); rejected: the public exploit chain
  requires building a working `BinaryFormatter` gadget chain, judged too complex to
  reliably reproduce in the time available.
- **CVE-2026-41089** (Netlogon/CLDAP stack buffer overflow); rejected after a genuine
  methodology catch: an initial `Get-ComputerInfo` check reported only the major OS build
  number (`26100`) and suggested the server was vulnerable. Checking the full build string
  (`UBR`, via `HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion`) showed the real patch
  level was `26100.32230`, well above the vulnerable threshold (`26100.8457`). The server
  was already patched. **Lesson recorded here:** always verify the full build/UBR, not
  just the major build number, before concluding a Windows host is vulnerable to a
  specific advisory.
- **Wireshark dissector CVEs** flagged by Nessus; rejected: Nessus had only inferred them
  from the application's self-reported version string, with no active test performed -
  too weak an evidence basis to cite as a confirmed finding.
- **A separate SSH-targeting exploit attempt**: explored during an earlier phase of lab
  setup, not carried through to a documented finding.

Given the CA's minimum bar (two CVE-based attacks on the self-built lab) was already met
by the WordPress chain and the kernel LPE, no further CVE was pursued against the Windows
Server; effort was redirected into fully evidencing post-exploitation impact instead.
