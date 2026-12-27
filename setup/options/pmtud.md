# Path MTU discovery options

💁 The following environment variables are all optional.

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `PMTUD_ICMP_ADDRESSES` | `1.1.1.1,8.8.8.8` | Comma separated list of IP addresses | Addresses used for ICMP path MTU discovery, tried in order for redundancy. Each one must answer ICMP echo requests |
| `PMTUD_TCP_ADDRESSES` | `1.1.1.1:53,8.8.8.8:53,1.1.1.1:443,8.8.8.8:443` and the same over IPv6 | Comma separated list of `ip:port` addresses | Addresses used for TCP path MTU discovery, tried in order for redundancy. Each one must have a listening TCP server on the port specified |

## How it works

When the VPN tunnel goes up, Gluetun discovers the largest MTU working over the tunnel and sets the MTU of the VPN interface to it, which takes up to six seconds. The ICMP discovery runs first and the TCP discovery refines its result, using the addresses of `PMTUD_ICMP_ADDRESSES` and `PMTUD_TCP_ADDRESSES`.

This is always done with OpenVPN. With WireGuard and AmneziaWG it is skipped when an explicit MTU is set with `WIREGUARD_MTU` or `AMNEZIAWG_MTU`.
