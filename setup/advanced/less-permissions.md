# Running with fewer permissions

Gluetun needs the `NET_ADMIN` capability and access to `/dev/net/tun` to create the tunnel interface and configure the firewall and routing in its network namespace.
It can otherwise run with all other capabilities dropped, `no-new-privileges`, a read-only root filesystem, and as a rootless Podman container or a restricted Kubernetes container.

## Common requirements

- Keep only the `NET_ADMIN` capability and drop all the others.
  The `NET_RAW` capability is only needed if you use ICMP health checks, path MTU discovery, or NAT-PMP on a kernel before version 5.7; Gluetun falls back to DNS health checks when ICMP is not permitted.
- Provide `/dev/net/tun`, for example with `--device /dev/net/tun` on Podman or a `CharDevice` host path volume on Kubernetes.
- If the WireGuard kernel module is not already loaded, load it on the host before starting Gluetun or use `WIREGUARD_IMPLEMENTATION=userspace`, since loading kernel modules requires the `SYS_MODULE` capability.
- Mount a writable directory at `/tmp`, since Gluetun writes its runtime files to `/tmp/gluetun`.
- With a read-only root filesystem:
  - Set `STORAGE_SERVERS_ENABLED=no` so Gluetun does not write to `/gluetun/servers`, or mount a writable volume at `/gluetun/servers`.
  - Gluetun rewrites `/etc/resolv.conf` to point to its internal DNS server on `127.0.0.1`. If `/etc/resolv.conf` is read-only, either make it writable or configure it with `nameserver 127.0.0.1` beforehand, so Gluetun does not need to modify it.
  - For OpenVPN, Gluetun adds a user entry to `/etc/passwd` when needed. If `/etc/passwd` is read-only or cannot be written and does not contain the user, Gluetun logs a warning and runs OpenVPN as root. WireGuard and AmneziaWG do not write to `/etc/passwd`.
- Set `PUID=0` and `PGID=0` inside the container so files written by the root process do not need an ownership change. On rootless Podman this is still an unprivileged host user because of the user namespace, and it lets you drop `CAP_CHOWN`.
- Gluetun normally listens on port `53` for its internal DNS server. If it cannot bind port `53` due to a permission error, it listens on a random unprivileged port and redirects port `53` to it with the firewall, so no `CAP_NET_BIND_SERVICE` or sysctl is required while the firewall is enabled. If you disable the firewall, either keep `CAP_NET_BIND_SERVICE` or set the `net.ipv4.ip_unprivileged_port_start=53` sysctl.

## Podman

Run Gluetun in a rootless Podman user namespace with a read-only root filesystem:

```sh
podman run --rm --name gluetun \
  --cap-drop=all \
  --cap-add=NET_ADMIN \
  --security-opt=no-new-privileges \
  --read-only \
  --tmpfs /tmp \
  --device /dev/net/tun \
  --env PUID=0 \
  --env PGID=0 \
  --env STORAGE_SERVERS_ENABLED=no \
  --env VPN_SERVICE_PROVIDER=private internet access \
  --env VPN_TYPE=wireguard \
  # ... remaining WireGuard and provider options
  qmcgaw/gluetun
```

Do not run the container as `--privileged`; only `NET_ADMIN` is needed.
Containers sharing Gluetun's network namespace can still connect with `--network=container:gluetun`, see [Connect a container to Gluetun](../connect-a-container-to-gluetun.md).
If Podman mounts `/etc/resolv.conf` read-only in your setup, either bind mount a writable copy over it or pass `--dns=127.0.0.1` so it already points to Gluetun's DNS server.

## Kubernetes

Use a `NET_ADMIN`-only security context, a read-only root filesystem, an `emptyDir` mounted at `/tmp`, and a host path for `/dev/net/tun`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gluetun
spec:
  dnsPolicy: None
  dnsConfig:
    nameservers:
      - 127.0.0.1
    options:
      - name: ndots
        value: "1"
  containers:
    - name: gluetun
      image: ghcr.io/qdm12/gluetun
      securityContext:
        capabilities:
          drop: ["ALL"]
          add: ["NET_ADMIN"]
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        seccompProfile:
          type: RuntimeDefault
      env:
        - name: PUID
          value: "0"
        - name: PGID
          value: "0"
        - name: STORAGE_SERVERS_ENABLED
          value: "no"
        - name: VPN_SERVICE_PROVIDER
          value: private internet access
        - name: VPN_TYPE
          value: wireguard
        # ... remaining WireGuard and provider options
      volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: tun
          mountPath: /dev/net/tun
  volumes:
    - name: tmp
      emptyDir:
        medium: Memory
    - name: tun
      hostPath:
        path: /dev/net/tun
        type: CharDevice
```

Gluetun still starts as user ID `0` inside the container to set up the tunnel and firewall; do not set `runAsNonRoot: true`.
The `dnsConfig` setting makes `/etc/resolv.conf` already point to `127.0.0.1` for the pod, so Gluetun does not need to write to it and the other containers in the pod use Gluetun's DNS server.
If you need Kubernetes cluster DNS names from the pod, keep `/etc/resolv.conf` writable and let Gluetun capture the cluster DNS server before rewriting it, or configure your DNS setup accordingly.
See also the [Kubernetes page](kubernetes.md) for other Kubernetes-specific issues.
