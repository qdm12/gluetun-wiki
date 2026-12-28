# Kubernetes

## Sidecar container

All the containers of a Pod share the same network namespace, so Gluetun can be run as a [sidecar container][sidecar-containers]: an entry of `initContainers:` with `restartPolicy: Always`. Kubernetes starts the containers of the `containers:` section only once Gluetun reports it is up, and they all use its network stack, so all their traffic goes through the VPN tunnel.

[sidecar-containers]: https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/

> [!NOTE]
> Sidecar containers are stable since Kubernetes `v1.33`, and enabled by default since `v1.29`. Only entries of `initContainers:` accept `restartPolicy: Always`; setting it on a container of the `containers:` section is rejected.

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gluetun-example
  labels:
    app: gluetun-example
spec:
  replicas: 1
  # Two Gluetun pods landing on the same node can clash over IP rules,
  # see the `adding IPv6 rule` error below
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: gluetun-example
  template:
    metadata:
      labels:
        app: gluetun-example
    spec:
      initContainers:
        - name: gluetun
          image: ghcr.io/qdm12/gluetun
          restartPolicy: Always
          securityContext:
            capabilities:
              add: [NET_ADMIN]
            # Only needed with container runtimes which do not hand /dev/net/tun
            # out to containers by default, such as runc v1.2.0 to v1.2.3,
            # see https://github.com/qdm12/gluetun-wiki/blob/main/errors/tun.md
            #privileged: true
          # Kubernetes does not run the HEALTHCHECK instruction of the image,
          # so every probe below runs the health check itself
          startupProbe:
            exec:
              command: [/gluetun-entrypoint, healthcheck]
            initialDelaySeconds: 10
            periodSeconds: 5
            # The first start can be slow: server files may have to be
            # downloaded and the tunnel negotiated
            failureThreshold: 60
          livenessProbe:
            exec:
              command: [/gluetun-entrypoint, healthcheck]
            periodSeconds: 5
          readinessProbe:
            # Feeds the Ready condition of the pod, so a Service stops sending
            # traffic to it when the tunnel is down
            exec:
              command: [/gluetun-entrypoint, healthcheck]
            periodSeconds: 5
          env:
            # Adapt this to your provider, see setup/providers
            - name: VPN_SERVICE_PROVIDER
              value: protonvpn
            - name: VPN_TYPE
              value: wireguard
            - name: WIREGUARD_PRIVATE_KEY
              valueFrom:
                secretKeyRef:
                  name: protonvpn-wireguard
                  key: private-key
            - name: SERVER_COUNTRIES
              value: Netherlands
            # Ports listened on by the other containers of the pod
            - name: FIREWALL_INPUT_PORTS
              value: "8080"
            # Subnets the pod has to reach, such as the pod and service subnets
            #- name: FIREWALL_OUTBOUND_SUBNETS
            #  value: 10.244.0.0/16,10.96.0.0/12
          volumeMounts:
            - name: gluetun-data
              mountPath: /gluetun
      containers:
        # Workload of the pod, replace it with yours. Because it shares the
        # network stack of Gluetun, everything it sends goes through the tunnel.
        - name: app
          image: nicolaka/netshoot
          command:
            - /bin/sh
            - -c
            - |
              while true; do
                curl -sS https://ipinfo.io/json
                sleep 60
              done
          ports:
            - containerPort: 8080
      volumes:
        - name: gluetun-data
          persistentVolumeClaim:
            claimName: gluetun-data
```

The `curl` output in the logs of the `app` container should show the public IP address of the VPN exit server; see [test your setup](../test-your-setup.md) for other checks.

### Health checks

The image defines a `HEALTHCHECK` instruction, but Kubernetes ignores it, so the probes have to be declared in the pod specification, as done above. `/gluetun-entrypoint healthcheck` runs the same check as the image one: it queries the health server listening on `HEALTH_SERVER_ADDRESS` (`127.0.0.1:9999` by default), which verifies the VPN tunnel, DNS, and the public IP address allowlist. See [health check](../../faq/healthcheck.md) for all the details.

- The `startupProbe` is what gates the other containers: Kubernetes starts them once it succeeds. Give it a generous `failureThreshold`, since the first start downloads the server files of your provider and negotiates the tunnel.
- The `livenessProbe` restarts Gluetun when the tunnel is lost, instead of leaving it running without a working VPN.
- The `readinessProbe` of a sidecar container contributes to the `Ready` condition of the Pod, so a Service stops routing traffic to a Pod whose tunnel is down.

### Storage

Gluetun stores the VPN server files in `/gluetun/servers` (`STORAGE_SERVERS_DIRECTORY_PATH`), along with files you mount there such as client certificates, and the port forwarded for some providers. Mount a `PersistentVolumeClaim` at `/gluetun`, otherwise every container start re-downloads a few megabytes of server data and takes longer to connect:

```yml
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: gluetun-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 100Mi
```

A `ReadWriteOnce` claim is enough because the `Recreate` strategy never runs two Gluetun pods at the same time. Do not share the claim between several Gluetun pods: they would fight over the state stored in it.

### Exposing the application

Gluetun's firewall drops inbound traffic coming through the default interface, so every port listened on by the other containers of the Pod has to appear in [`FIREWALL_INPUT_PORTS`](../options/firewall.md), which the example does for `8080`. Ports are then exposed as usual, for example:

```yml
---
apiVersion: v1
kind: Service
metadata:
  name: gluetun-example
spec:
  selector:
    app: gluetun-example
  ports:
    - name: app
      port: 8080
      targetPort: 8080
```

`ClusterIP` Services and Ingress resources pointing at them work as in any other Pod. To get an address outside of the cluster, use `type: LoadBalancer`; with MetalLB a fixed address is requested with the `metallb.io/loadBalancerIPs` annotation (`spec.loadBalancerIP` is deprecated since Kubernetes `v1.24`), and several Services share one address with the `metallb.io/allow-shared-ip` annotation.

Because they share the same network stack, the other containers of the Pod also reach Gluetun itself on `localhost`, such as the [control server](control-server.md) and the metrics server.

### DNS resolution

By default Gluetun runs its own DNS server and points `/etc/resolv.conf` of the Pod at it. Since Gluetun `v3.41.0`, that server answers local names by forwarding them to the private resolvers found in `/etc/resolv.conf` when the container starts, which is the cluster DNS in a Pod: in-cluster names such as `app.namespace.svc.cluster.local` keep resolving. The `DNS_KEEP_NAMESERVER` option previously needed for this is obsolete and does nothing.

Reaching the cluster DNS and the in-cluster services also requires their subnets in [`FIREWALL_OUTBOUND_SUBNETS`](../options/firewall.md), otherwise the firewall drops the traffic. Note that this option must not overlap with the VPN tunnel address range. Names of services of your own network which resolve to a private IP address are blocked by DNS rebinding protection; see the [reverse proxy section](#networking-for-reverse-proxies-running-on-the-local-network-when-using-gluetuns-dns) below.

**Credits to [@MicahBird](https://github.com/MicahBird), [@Sharpie](https://github.com/Sharpie), [@SisyphusMD](https://github.com/SisyphusMD) and everyone who took part in the [sidecar discussion](https://github.com/qdm12/gluetun-wiki/pull/7)**

## Common errors

### `adding IPv6 rule: ...: file exists`

This is caused by two factors:

1. Kubernetes shares IP rules across the entire pod even if multiple Gluetun containers are running in the same pod
1. Abrupt Gluetun exits which can be caused by a node shutdown, power event or just Gluetun hanging at shutdown (I'm working on fixing this)

To resolve this, change the update strategy from `RollingUpdate` to `Recreate` strategy AND add post start command to ensure IP rules are deleted, for example for WireGuard:

```yml
apiVersion: apps/v1
kind: Deployment
spec:
  strategy:
    type: Recreate
  template:
    spec:
      containers:
        - name: vpn
          image: qmcgaw/gluetun
          lifecycle:
            postStart:
              exec:
                command: ["/bin/sh", "-c", "(ip rule del table 51820; ip -6 rule del table 51820) || true"]
          # ...
```

**Credits to [@kvangent](https://github.com/kvangent)**

See the [original issue #2521 comment which resolved this](https://github.com/qdm12/gluetun/issues/2521#issuecomment-2453592258)

## Networking for reverse proxies running on the local network when using Gluetun's DNS

If you want Gluetun to be able to access a service running behind a reverse proxy on your local network, you can use the `hostAliases` directive and configure some Gluetun options to do so.

- Provide a [hostAliases](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/#adding-additional-entries-with-hostaliases) directive that maps the provided domain(s) to an IP address for the entire pod.
- Define the appropriate [`FIREWALL_OUTBOUND_SUBNETS`](../options/firewall.md) environmental variable to unblock the appropriate subnet(s) in Gluetun.
- Define the appropriate [`DNS_REBINDING_PROTECTION_EXEMPT_HOSTNAMES`](../options/dns.md) to leave the desired domains unblocked.

Wildcard domains are not supported in `/etc/hosts`, so a `hostAlias` must be configured for each individual domain.

Note DNS tools such as `nslookup` won't resolve your names defined in `/etc/hosts`, but the OS and tools using the OS DNS system will, such as `curl` for example.

An example deployment:

```yml
apiVersion: apps/v1
kind: Deployment
  # ...
spec:
  # ...
  template:
    spec:
      hostAliases:
        - ip: "192.168.13.37"
          hostnames:
            - "example.org"
            - "subdomain1.example.org"
        - ip: "192.168.13.38"
          hostnames:
            - "subdomain2.example.org"
      containers:
        - name: gluetun
          image: ghcr.io/qdm12/gluetun
          securityContext:
            capabilities:
              add: [ "NET_ADMIN" ]
          env:
            - name: FIREWALL_OUTBOUND_SUBNETS
              value: "192.168.13.37/32,192.168.13.38/32"
            - name: DNS_REBINDING_PROTECTION_EXEMPT_HOSTNAMES
              value: "example.org,subdomain1.example.org,subdomain2.example.org"
  # ...
```
