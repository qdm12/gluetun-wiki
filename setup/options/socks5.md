# SOCKS5 options

## Environment variables

The following environment variables are all optional.

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `SOCKS5_ENABLED` | `off` | `on`, `off` | Enable the internal SOCKS5 proxy |
| `SOCKS5_LISTENING_ADDRESS` | `:1080` | Listening address | Internal listening address for SOCKS5 |
| `SOCKS5_USER` | | | Username to use to connect to the SOCKS5 proxy, must be set with `SOCKS5_PASSWORD` |
| `SOCKS5_PASSWORD` | | | Password to use to connect to the SOCKS5 proxy, must be set with `SOCKS5_USER` |
| `SOCKS5_ALLOWED_CIDRS` | | Comma separated list of CIDRs, for example `192.168.1.2/32,10.0.0.0/8` | Client networks allowed to use the SOCKS5 proxy. When left unset, every client IP address is allowed |

Both TCP and UDP are relayed (`UDP ASSOCIATE` requests are supported), so UDP-based protocols such as DNS or QUIC also work through the proxy.
