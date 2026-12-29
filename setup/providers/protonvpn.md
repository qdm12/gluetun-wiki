# ProtonVPN

## TLDR

```sh
# OpenVPN
docker run -it --rm --cap-add=NET_ADMIN --device /dev/net/tun \
-e VPN_SERVICE_PROVIDER=protonvpn \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e SERVER_COUNTRIES=Netherlands qmcgaw/gluetun
```

```sh
# Wireguard
docker run -it --rm --cap-add=NET_ADMIN --device /dev/net/tun \
-e VPN_SERVICE_PROVIDER=protonvpn \
-e VPN_TYPE=wireguard \
-e WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU= \
-e SERVER_COUNTRIES=Netherlands qmcgaw/gluetun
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
      - VPN_SERVICE_PROVIDER=protonvpn
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=wOEI9rqqbDwnN8/Bpp22sVz48T71vJ4fYmFWujulwUU=
      - SERVER_COUNTRIES=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=protonvpn`

### OpenVPN only

- `OPENVPN_USER` is your **OPENVPN specific** username. Find it at [account.proton.me/u/0/vpn/OpenVpn](https://account.proton.me/u/0/vpn/OpenVpn).
- `OPENVPN_PASSWORD`

### WireGuard only

- `VPN_TYPE=wireguard`
- `WIREGUARD_PRIVATE_KEY` is your 32 byte key in base64 format. The private key can be obtained by [generating a WireGuard configuration file](https://account.proton.me/u/0/vpn/WireGuard) and copy the displayed `PrivateKey` value. Note this value works for all ProtonVPN servers. 💁 [Guide on how to generate a configuration file](https://protonvpn.com/support/wireguard-configurations/)

#### Getting the key from the command line

If you would rather not click through the web dashboard (headless host, scripted setup), the third party tool [protonvpn-wg-confgen](https://github.com/hatemosphere/protonvpn-wg-confgen) logs in to your Proton account and generates the same kind of configuration file:

```sh
protonvpn-wg-confgen --username myuser --countries NL --output proton.conf
grep PrivateKey proton.conf
```

- Add `--port-forwarding` for NAT-PMP or `--moderate-nat` for Moderate NAT, the same options the dashboard offers
- The key is valid for a year. `--renew-serial` extends it without changing the key, so your Gluetun configuration stays as it is

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of countries
- `SERVER_REGIONS`: Comma separated list of regions
- `SERVER_CITIES`: Comma separated list of cities
- `SERVER_HOSTNAMES`: Comma separated list of server hostnames. Beware this is the narrowest filter, so if you set this to a single hostname and this hostname disappears from the Gluetun servers data due to an update, your container will no longer work until this filter is changed. I would suggest avoiding it unless you know this reliability risk.
- `FREE_ONLY`: Filter only free tier servers by setting it to `on`. It defaults to `off`.
- `STREAM_ONLY`: Filter only streaming servers by setting it to `on`. It defaults to `off`.
- `SECURE_CORE_ONLY`: Filter only secure core servers by setting it to `on`. It defaults to `off`.
- `TOR_ONLY`: Filter only TOR servers by setting it to `on`. It defaults to `off`.
- `PORT_FORWARD_ONLY`: Filter only port-forwarding enabled (aka *p2p*) servers by setting it to `on`. It defaults to `off`.
- `OPENVPN_ENDPOINT_PORT`: Custom OpenVPN server endpoint port to use
  - For TCP: `443`, `5995` or `8443`
  - For UDP: `80`, `443`, `1194`, `4569`, `5060` or `51820`
  - Defaults are `1194` for UDP and `443` for TCP
- `VPN_PORT_FORWARDING`: defaults to `off` and can be set to `on` to enable port forwarding on the VPN server.
- `OPENVPN_PROTOCOL`: `udp` or `tcp`, defaults to `udp`
- `UPDATER_PROTONVPN_EMAIL`: Your Proton email. If you need paid servers data, you must use a paid account. Otherwise I recommend creating a free throwaway account for this.
- `UPDATER_PROTONVPN_PASSWORD`: Your Proton password. If you need paid servers data, you must use a paid account. Otherwise I recommend creating a free throwaway account for this.
- `UPDATER_PROTONVPN_TOTP_SECRET`: If your account uses 2FA TOTP, set this to your TOTP hex secret key, obtained through the Proton web ui when turning on 2FA TOTP. Gluetun then generates a code for every servers data update. Alternatively, [update with the command line](../servers.md#update-using-the-command-line) and pass `-proton-totp-code=123456` from your authenticator app, to avoid exposing your TOTP secret key. If your account requires human verification instead, the URL to complete is printed in the logs.

## VPN server port forwarding

Requirements:

- `VPN_PORT_FORWARDING=on`
- For WireGuard only, when [generating a configuration file](https://account.proton.me/u/0/vpn/WireGuard), under `Select VPN options`, enable `NAT-PMP (Port Forwarding)`
- For OpenVPN only, append `+pmp` to your OpenVPN username (thanks to [@mortimr](https://github.com/qdm12/gluetun/issues/1760#issuecomment-1669518288)). If needed, see the [ProtonVPN OpenVPN port forwarding documentation](https://protonvpn.com/support/port-forwarding-manual-setup#openvpn).

ProtonVPN will forward a random port. See [vpn port forwarding options](../advanced/vpn-port-forwarding.md) for ways to access the forwarded port. Additionally it is also available in the logs and can be redirected automatically using [port forwarding options](../options/port-forwarding.md). Subsequently you can setup your favorite software to listen on the given port, or use redirection. Redirection might not be sufficient in all cases, as the software (i.e. Torrenting) may broadcast the port it's listening on which is not the redirected port.

## Multi hop regions

Simply set the `SERVER_HOSTNAMES` environment variable to a hostname corresponding to a multi hop region (see [Servers](#servers)).

For example setting `SERVER_HOSTNAMES=ch-us-01a.protonvpn.com` would set a multi hop with entry in Switzerland and exit in the US.

## Moderate NAT/NAT type 2

Paid ProtonVPN subscribers can optionally use [Moderate NAT](https://protonvpn.com/support/moderate-nat/) on their connections.

- OpenVPN: append `+nr` to your ProtonVPN username
- WireGuard: when [generating a configuration file](https://account.proton.me/u/0/vpn/WireGuard), under `Select VPN options`, enable `Moderate NAT`

## Servers

To see a list of servers available, [list the VPN servers with Gluetun](../servers.md#list-of-vpn-servers).
