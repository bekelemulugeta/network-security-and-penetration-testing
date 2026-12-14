# GNS3 Topology Notes

## Node list

| Node | Role | IP / Segment |
|---|---|---|
| Cloud | External internet representation | N/A |
| ISP_Sw | ISP-side switch | N/A |
| Kali-Attacker | Attacker workstation, dual-homed | `192.168.100.10` (lab) + NAT (internet) |
| pfsenseFirewall | Perimeter firewall | WAN (`192.168.100.1`) / LAN (`172.16.0.1`) |
| SW2 | DMZ switch, pfSense LAN side | `172.16.0.0/24` |
| R2 | OSPF router, DMZ-facing | `172.16.0.2` (DMZ) / `10.0.12.1` (to R1) |
| R1 | OSPF core router | `10.0.12.2`, `10.0.16.2`, `192.168.30.1` (gateway) |
| R4 | OSPF router, off R1 via S2 | `10.0.46.2` (to R6) |
| R6 | OSPF router, secure-segment-facing | `10.0.16.1` (to R1), `10.0.46.1` (to R4), `192.168.20.1` (gateway) |
| ESW1 / SW1 | Internal corporate switching | `192.168.30.0/24` |
| SW3 | Secure segment switch | `192.168.20.0/24` |
| Ubuntu-Web-Server | WordPress target, Internal Corporate LAN | `192.168.30.22` |
| Windows-AD-Server | Domain controller, secure segment | `192.168.20.10` |
| PC1 | Secure segment client | `192.168.20.0/24` |
| VPC1 | Internal Corporate LAN client | `192.168.30.0/24` |
| S2 | Node off R4 | link to R1 |

Earlier design notes also listed a dedicated DMZ web host (VPCS) directly on SW2,
plus additional Internal Corporate LAN hosts (Storage, S1, VPC2, PC3). These were
removed from the final build; the diagram above is the authoritative, as-built
topology; anything from earlier planning notes that isn't in it should be treated
as superseded, not missing.

## Addressing scheme

| Segment | CIDR | Notable hosts |
|---|---|---|
| External/WAN (attacker side) | `192.168.100.0/24` | Kali `.10`, pfSense WAN `.1` |
| DMZ (pfSense LAN ↔ R2) | `172.16.0.0/24` | pfSense LAN `.1`, R2 `.2` |
| **Internal Corporate LAN** (behind R1) | `192.168.30.0/24` | R1 gateway `.1`, Ubuntu/WordPress `.22` |
| Secure network (behind R6) | `192.168.20.0/24` | R6 gateway `.1`, Windows Server `.10`, PC1 |
| R2 ↔ R1 transit | `10.0.12.0/30` | R2 `.1`, R1 `.2` |
| R6 ↔ R1 transit | `10.0.16.0/30` | R6 `.1`, R1 `.2` |
| R6 ↔ R4 transit | `10.0.46.0/30` | R6 `.1`, R4 `.2` |

Note: the Ubuntu/WordPress target sits on the **Internal Corporate LAN**
(`192.168.30.0/24`), not the DMZ. The actual DMZ (`172.16.0.0/24`) is the transit
segment between pfSense's LAN interface and R2; it no longer hosts a dedicated
end device in the final build, but it's still a distinct hop the DMZ→WAN asymmetry
in the pfSense notes refers to.

## Routing design

OSPF runs across R1, R2, R4, R6. pfSense itself is not an OSPF participant: it's
the network edge, not an internal router, and uses a static route instead. See
[`../routing/ospf-config.md`](../routing/ospf-config.md) for the actual per-router
OSPF and static-route configuration.

R2 sits closest to the firewall and originates a default route (`0.0.0.0/0`) into
OSPF (`default-information originate`) so internal hosts have a return path to the
internet/WAN side via pfSense. R1 is the core router carrying routes to both the
Internal Corporate LAN and, via R6, the secure network; R4 hangs off R6 with S2
attached to it.

From the compromised Ubuntu host's perspective, the Windows Server's subnet is a
*routed*, not directly connected, network; reachable via OSPF-advertised routes,
with policy (not topology) meant to prevent an external attacker from reaching it
directly. This distinction is what Finding 3's lateral-movement demonstration
exploits.

## VM integration

Kali, the Ubuntu/WordPress target, and the Windows Server ran as VirtualBox VMs
imported into GNS3 (UDP tunnel networking, Generic Driver adapter attachment). Kali
was additionally given a second, NAT-only VirtualBox adapter purely for internet
access (tool/wordlist downloads), kept logically separate from the lab-facing
interface and its routing table.
