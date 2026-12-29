# IPv6

💁 [@Vexz00](https://github.com/Vexz00) confirmed [nothing is leaking using IPv6](https://github.com/qdm12/gluetun-wiki/issues/70) 🎉

If you find something suspect related to IPv6, please create an issue on this repository 😉

## Setup

1. First make sure your VPN provider supports dual stack IPv4+IPv6. Notably Mullvad and AirVPN support it, but other providers may not.
   Related note is that the VPN server IP address you connect can be either IPv4 or IPv6, it does not matter to support dual stack.
1. Ensure your Kernel has IPv6

    ```sh
    lsmod | grep ipv6
    ```

   Should show something.
1. On your Docker host, edit and create if needed `/etc/docker/daemon.json` with the following JSON key-value pairs:

    ```json
    {
      "ipv6": true,
      "fixed-cidr-v6": "2001:db8:1::/64",
      "experimental": true,
      "ip6tables": true
    }
    ```

   ⚠️ Ensure to change the [documented address `2001:db8:1::/64`](https://en.wikipedia.org/wiki/Reserved_IP_addresses#IPv6) with a valid IPv6 network. The default IPv4 pools are from the private address range, the IPv6 equivalent would be ULA networks.

   [Reference: Docker documentation on IPv6](https://docs.docker.com/config/daemon/ipv6/#use-ipv6-for-the-default-bridge-network)
1. Restart the Docker daemon to reload its JSON configuration. Most Linux distributions use `sudo systemctl restart docker` to do this.
1. Edit your Gluetun `docker-compose.yml` and add the `sysctls` section:

    ```yaml
    services:
      gluetun:
        # ...
        sysctls:
          - net.ipv6.conf.all.disable_ipv6=0
    ```

1. You also need the bridge network in which Gluetun is running to support IPv6. For example

    ```yml
    networks:
      internet:
        enable_ipv6: true
        ipam:
          config:
            - subnet: 172.26.0.0/16
            - subnet: 2001:db8:1::/64 # Match the one in the Docker daemon configuration
    ```

1. Depending on the VPN protocol used:
    - OpenVPN: the IPv6 server address and configuration will automatically be picked up if IPv6 support is detected
    - WireGuard: modify the `WIREGUARD_ADDRESSES` value to have both an IPv4 and IPv6 address. Note if you only set an IPv6 WireGuard address, all IPv4 traffic won't go through which is undesirable.
1. Test your setup:
    1. Launch your docker-compose stack
    1. Run:

        ```sh
        sudo docker run --rm --network=container:gluetun alpine:3.22 sh -c "apk add curl && curl -6 --silent https://ipv6.ipleak.net/json/"
        ```

       And this should show the IPv6 address of the VPN server.

## IPv6 connectivity check

Gluetun checks the IPv6 connectivity of your network by dialling the TCP `ip:port` addresses of `IPV6_CHECK_ADDRESSES`, which default to the Cloudflare and Google DNS servers. When none of them can be reached, the default IPv6 route of a WireGuard or AmneziaWG tunnel is replaced with an unreachable route, so that IPv6 connections fail immediately instead of hanging when your provider does not route your IPv6 address.

Set `IPV6_CHECK_ADDRESSES` to addresses you know answer over IPv6 if your provider does route IPv6 but the check fails, and note all the addresses have to be IPv6 addresses.

## IPv6 support level

With the image tag `:latest` and from `:v3.42.0`, the IPv6 support level of the container host is detected at start, based on the IPv6 routes listed by the kernel and, when there is a default IPv6 route, on the `IPV6_CHECK_ADDRESSES` dials. Everything IPv6 depends on it:

| Level | Detected when | Consequences |
| --- | --- | --- |
| unsupported | no IPv6 route at all is found | no IPv6 tunnel address, route nor firewall rule is set up, and VPN endpoints resolving to an IPv6 address are not picked |
| supported | an IPv6 route is found, but no default IPv6 route answers, for example on an IPv4-only network where only the link-local route exists | the tunnel is expected to bring IPv6 connectivity, so the IPv6 tunnel address, routes and firewall rules are set up, while VPN endpoints stay IPv4 only |
| internet | a default IPv6 route exists and one of `IPV6_CHECK_ADDRESSES` answers through it | IPv6 VPN endpoints are eligible too, on top of the IPv6 tunnel address, routes and firewall rules |

The detection runs while the firewall is being set up, when everything is blocked: an ephemeral rule allows TCP traffic towards each checked address and port, and it is removed as soon as that address has been dialled. The detection can be followed with `LOG_LEVEL=debug`.
