# Mullvad

## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN --device /dev/net/tun \
-e VPN_SERVICE_PROVIDER=mullvad \
-e VPN_TYPE=wireguard \
-e WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU= \
-e WIREGUARD_ADDRESSES="10.64.222.21/32" \
-e SERVER_CITIES=amsterdam qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    environment:
      - VPN_SERVICE_PROVIDER=mullvad
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU=
      - WIREGUARD_ADDRESSES=10.64.222.21/32
      - SERVER_CITIES=Amsterdam
```

⚠️ [Openvpn has been removed by Mullvad since 15th January 2026](https://mullvad.net/en/blog/removing-openvpn-15th-january-2026) hence the openvpn example has been removed from here.

## Required environment variables

- `VPN_SERVICE_PROVIDER=mullvad`
- `WIREGUARD_PRIVATE_KEY` is your 32 bytes key in base64 format. The private key can only be obtained by [generating a WireGuard configuration file](https://mullvad.net/en/account/wireguard-config). The `Wireguard Key` displayed on the [Devices](https://mullvad.net/en/account/devices) page on Mullvad is *not* the private key that is required. Generate a WireGuard configuration file, download the zip file, extract any of the `.json` files within and use the `PrivateKey` value. Note this value is the same for all Mullvad servers. 💁 [Screenshots on how to obtain it](https://github.com/qdm12/gluetun/discussions/805#discussioncomment-2026642).
- `WIREGUARD_ADDRESSES` is the WireGuard IP network interface address in CIDR format `xx.xx.xx.xx/xx`. To obtain it, first download a WireGuard configuration file using same steps as for `WIREGUARD_PRIVATE_KEY` above. In the configuration file, locate the `Address` value. This one should contain a comma delimited list of an IPv4 and IPv6 address, so use the IPv4 address (usually the first one) as the value for the `WIREGUARD_ADDRESSES` environment variable. Note this is the same value for all Mullvad servers and for your private key. 💁 [Screenshots on how to obtain it](https://github.com/qdm12/gluetun/discussions/805#discussioncomment-2026642).

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of countries
- `SERVER_CITIES`: Comma separated list of cities
- `SERVER_HOSTNAMES`: Comma separated list of server hostnames. Beware this is the narrowest filter, so if you set this to a single hostname and this hostname disappears from the Gluetun servers data due to an update, your container will no longer work until this filter is changed. I would suggest avoiding it unless you know this reliability risk.
- `ISP`: Comma separated list of ISPs
- `OWNED_ONLY`: If the VPN server is owned by Mullvad. It defaults to `no`, meaning it includes all servers. It can be set to `yes`.
- `WIREGUARD_ENDPOINT_PORT` which can be any value and defaults to `51820`

## Servers

To see a list of servers available, [list the VPN servers with Gluetun](../servers.md#list-of-vpn-servers).

## Internal Mullvad SOCKS5 proxy servers

Once connected to Mullvad via OpenVPN or WireGuard, you can [connect to their internal SOCKS5 proxy servers](https://mullvad.net/en/servers). However, since these are resolving hostnames to private IP addresses (i.e. `fi-hel-wg-socks5-003.relays.mullvad.net` -> `10.1.2.3`), you need to specify in Gluetun `DNS_REBINDING_PROTECTION_EXEMPT_HOSTNAMES=*.relays.mullvad.net`.
