# pfSense Firewall and Routing Notes

## Role

pfSense acts as the perimeter firewall between the external/WAN segment (Kali) and
the internal routed network, not a simulated ACL, but a real stateful firewall
with its own routing and logging.

## Interface assignment

- **WAN (`em0`)**: faces `ISP_Sw` / Kali's segment.
- **LAN (`em1`)**: faces `SW2` / the internal routed network.

## Key configuration points

- **"Block private networks and bogon networks" on WAN**: enabled by default,
  silently drops RFC1918-sourced traffic arriving on WAN. Since this entire lab uses
  private addressing even on the "WAN" side, this had to be disabled, otherwise all
  traffic from Kali was dropped before any custom rule was evaluated.
- **Routing**: pfSense was configured with gateway/static routing directing traffic
  between the WAN segment and the internal routed network via R2, making it an
  active routing participant, not just an edge filter.
- **Firewall rules**: explicit Pass/Block rules control which segments Kali can
  reach. Used to deliberately demonstrate that Kali could not reach the Windows
  Server's secure subnet directly (the control the Finding 3 pivot bypasses via a
  compromised internal host, not by breaking the firewall itself).
- **Stateful behaviour**: pfSense keeps a connection-state table
  (Diagnostics → States). A rule change does not retroactively apply to already
  established states; the state table had to be reset after tightening or loosening
  a rule for the new policy to take effect immediately.
- **Logging**: Status → System Logs → Firewall was used throughout testing as a
  diagnostic and evidentiary tool, confirming exactly which rule a packet matched
  (pass or block). This was essential both for troubleshooting (catching the
  default bogon-block rule silently dropping traffic) and for independently
  corroborating the Finding 3 pivot evidence from the firewall's own point of view.

## Example rule logic (WAN tab)

```
Action   Protocol  Source              Destination         Port    Notes
Pass     TCP       192.168.100.10/32   192.168.30.22       80,443  Kali -> Ubuntu web server only
Block    *         192.168.100.0/24    192.168.20.0/24      *      Deny Kali -> secure segment directly
Block    *         *                   *                    *      Default deny (logged)
```

Ubuntu's own egress to WAN (for the Finding 3 reverse tunnel) is permitted under a
rule along the lines of "Ubuntu to Internet"; this asymmetry (the Internal Corporate
LAN can dial out, WAN cannot dial in to the secure segment) is the precondition the
pivot relies on.
