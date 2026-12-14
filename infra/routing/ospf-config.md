# OSPF and Static Routing Configuration

Area 0, single-area OSPF across the four Cisco 7200 routers (R1, R2, R4, R6).
pfSense is **not** an OSPF speaker; it's the network edge, so it carries a plain
static default route instead, and the internal routers learn "how to get to the
internet" via `default-information originate` redistributed from R2.

## R2 (DMZ-facing)

```
router ospf 1
 network 172.16.0.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 172.16.0.1
```

The static default route points at pfSense's LAN IP (`172.16.0.1`); this is R2's
gateway of last resort for anything outside the internal network, and
`default-information originate` propagates that default route on to R1/R6/R4 via
OSPF.

## R1 (core)

```
router ospf 1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.16.0 0.0.0.3 area 0
 network 192.168.30.0 0.0.0.255 area 0
```

## R6 (secure-segment-facing)

```
router ospf 1
 network 10.0.16.0 0.0.0.3 area 0
 network 10.0.46.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 0
```

## R4

```
router ospf 1
 network 10.0.46.0 0.0.0.3 area 0
```

**Note on R4/S2:** the original planning notes only gave R4 the `10.0.46.0/30`
link back to R6 (a dead-end router at that point). The final as-built topology
adds node **S2** off R1 near R4 (see the topology diagram and
[`../gns3/topology-notes.md`](../gns3/topology-notes.md)). If S2 sits on its own
subnet, R4 needs an additional `network ... area 0` statement for that segment -
that statement isn't in the original source material and should be confirmed
against the live running-config before treating this file as complete/final.

## pfSense static routes back to the internal network

pfSense doesn't run OSPF, so it needs explicit static routes back to everything
behind R2 (via R2's DMZ-facing IP, `172.16.0.2`):

| Destination | Gateway |
|---|---|
| `192.168.30.0/24` (Internal Corporate LAN) | `172.16.0.2` |
| `192.168.20.0/24` (Secure network) | `172.16.0.2` |

Configured under **System → Routing → Static Routes → Add** in the pfSense GUI.
