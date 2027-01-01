# Running with fewer permissions

Gluetun needs the `NET_ADMIN` capability and access to `/dev/net/tun` to create the tunnel interface and configure the firewall and routing in its network namespace.
It can otherwise run with all other capabilities dropped, `no-new-privileges`, a read-only root filesystem, and as a rootless Podman container or a restricted Kubernetes container.

## Common requirements

- Keep only the `NET_ADMIN` capability and drop all the others.
  The `NET_RAW` capability is needed for ICMP health checks and ICMP path MTU discovery, and for NAT-PMP on kernels before version 5.7.
  Without `NET_RAW`, health checks fall back to DNS and path MTU discovery falls back to TCP.
- Provide `/dev/net/tun`, for example with `--device /dev/net/tun` on Podman or a `CharDevice` host path volume on Kubernetes.
- Mount a writable directory at `/tmp/gluetun`, since Gluetun writes its runtime files to `/tmp/gluetun`.
- When using the userspace WireGuard implementation, mount a writable directory at `/run` (for example an `emptyDir` in Kubernetes), since WireGuard creates its UAPI socket under `/run/wireguard`.
- With a read-only root filesystem:
  - Gluetun logs a warning if it cannot write to `/gluetun/servers`; set `STORAGE_SERVERS_ENABLED=no` to disable it, or mount a writable volume at `/gluetun/servers`.
  - Gluetun rewrites `/etc/resolv.conf` to point to (usually) its own DNS server (127.0.0.1) or the plaintext DNS addresses configured.
    If `/etc/resolv.conf` is read-only, configure it with the desired nameservers (usually `nameserver 127.0.0.1`) before Gluetun starts, so Gluetun parses it and understands there is nothing to write.
  - For OpenVPN, Gluetun adds a `nonrootuser` entry with the configured `PUID`/`PGID` (1000 by default) to `/etc/passwd` if it does not exist already.
    If a user with that UID already exists, Gluetun reuses its username.
    If `/etc/passwd` is read-only and does not contain the user, Gluetun logs a warning and runs OpenVPN as root.
- Set `PUID=0` and `PGID=0` to avoid `/etc/passwd` writes and needing `CAP_CHOWN` for status files.
- With `CAP_CHOWN` dropped, Gluetun cannot change the ownership of its status files; they remain owned by (container) `root:root` and Gluetun logs a warning.
  Adjust your expectations for these files.
- Gluetun normally listens on port `53` for its internal DNS server.
  If it cannot bind port `53` due to a permission error, it listens on a random unprivileged port and redirects port `53` to it with the firewall.
  Alternatively you can set the `CAP_NET_BIND_SERVICE` capability or set the `net.ipv4.ip_unprivileged_port_start=53` sysctl.

## Podman

Run Gluetun in a rootless Podman user namespace with a read-only root filesystem:

```sh
podman run \
  --cap-drop=all \
  --cap-add=NET_ADMIN \
  --security-opt=no-new-privileges \
  --read-only \
  --tmpfs /tmp/gluetun \
  --device /dev/net/tun \
  --dns=127.0.0.1 \
  # ... remaining options
  ghcr.io/qdm12/gluetun
```

## Docker

Run Gluetun with a read-only root filesystem:

```sh
docker run \
  --cap-drop=all \
  --cap-add=NET_ADMIN \
  --security-opt=no-new-privileges \
  --read-only \
  --tmpfs /tmp/gluetun \
  --device /dev/net/tun \
  --dns=127.0.0.1 \
  # ... remaining options
  ghcr.io/qdm12/gluetun
```

## Kubernetes

Use a `NET_ADMIN`-only security context, a read-only root filesystem, an `emptyDir` mounted at `/tmp/gluetun`, and a host path for `/dev/net/tun`:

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
        # ... other options
      volumeMounts:
        - name: tmp
          mountPath: /tmp/gluetun
        - name: run
          mountPath: /run
        - name: tun
          mountPath: /dev/net/tun
  volumes:
    - name: tmp
      emptyDir:
        medium: Memory
    - name: run
      emptyDir: {}
    - name: tun
      hostPath:
        path: /dev/net/tun
        type: CharDevice
```

Gluetun still starts as (container) root inside the container to set up the tunnel and firewall; do not set `runAsNonRoot: true`.

Keeping `/etc/resolv.conf` writable (for example by bind-mounting a writable file over it) lets Gluetun read the pod or cluster nameservers before rewriting `/etc/resolv.conf` to `127.0.0.1`, so local and cluster names continue to resolve through Gluetun.

If `/etc/resolv.conf` must stay read-only, configure it with `nameserver 127.0.0.1` beforehand, as `dnsConfig` does above.
Gluetun then skips rewriting it, but cannot capture the cluster DNS server, so local and cluster names will not resolve through Gluetun.

## Seccomp

Container runtimes already apply their default seccomp profile, which works with Gluetun.
For a stricter default-deny allowlist, use the [Gluetun seccomp profile](https://github.com/passteque/gluetun/blob/master/seccomp.json):

- Docker: `--security-opt seccomp=/path/to/seccomp.json`
- Podman: `--security-opt seccomp=/path/to/seccomp.json` or `SeccompProfile=/path/to/seccomp.json` in a Quadlet unit.
- Kubernetes: set `seccompProfile.type: Localhost` and `seccompProfile.localhostProfile` to the profile path relative to the kubelet seccomp root.
  The example above uses `RuntimeDefault`.

### Excluded syscalls

The profile uses `SCMP_ACT_ERRNO` with `ENOSYS`, so any syscall not in the allowlist is denied.
Normal Gluetun operation (firewall setup, DNS, HTTP/SOCKS proxies, health checks, and userspace or already-loaded kernel WireGuard) works under the profile.
The following capability-gated or rare fallback paths are intentionally not allowed:

- **Kernel module auto-loading (`CAP_SYS_MODULE`)**: `init_module`, `finit_module`, `delete_module`, `query_module`.
  Gluetun tries to load `wireguard` and `nf_conntrack_netlink` when not already available, but with the profile it falls back to checking `/proc/config.gz`.
  Use built-in or preloaded kernel modules, or userspace WireGuard.
- **Creating `/dev/net/tun` (`CAP_MKNOD`)**: `mknod`, `mknodat`.
  Pass the device into the container instead (`--device /dev/net/tun` on Podman/Docker or a `hostPath` `CharDevice` volume on Kubernetes).
- **Mounts, namespaces and chroot**: `mount`, `umount`, `umount2`, `pivot_root`, `chroot`, `unshare`, `setns`, `mount_setattr`, `move_mount`, `open_tree`, `fsopen`, `fsconfig`, `fsmount`, `fspick`.
- **Host, time and audit administration**: `sethostname`, `setdomainname`, `settimeofday`, `stime`, `clock_settime`, `clock_settime64`, `clock_adjtime`, `adjtimex`, `reboot`, `kexec_load`, `kexec_file_load`, `swapon`, `swapoff`, `syslog`, `acct`, `quotactl`, `quotactl_fd`, `ioperm`, `iopl`, `vhangup`, `seccomp`.
- **Tracing, process control and kernel instrumentation**: `ptrace`, `process_vm_readv`, `process_vm_writev`, `process_madvise`, `process_mrelease`, `kcmp`, `pidfd_getfd`, `bpf`, `perf_event_open`, `userfaultfd`, `keyctl`.
- **`io_uring`**: `io_uring_setup`, `io_uring_enter`, `io_uring_register`.
  Linux's asynchronous I/O interface; Gluetun does not use it and it is excluded to reduce kernel attack surface.
- **SysV/POSIX IPC and mqueues**: `ipc`, `msg*`, `sem*`, `shm*`, `mq_*`.
- **xattrs, memory locking and other optional interfaces**: the xattr family, `mlock*`, `munlock*`, `mbind`, `get_mempolicy`, `set_mempolicy`, `mincore`, `msync`, `readahead`, `pkey_*`, `memfd_secret`, `landlock_*`, `fanotify_*`, `name_to_handle_at`, `open_by_handle_at`, `lookup_dcookie`, `remap_file_pages`.
- **Legacy/unused compatibility calls**: `personality`, `capget`, `accept`, `creat`, `fallocate`, `get_robust_list`, `getcpu`, `inotify_init`, `mkdir`, `readlink`, `setfsgid`, `setfsuid`, `sigprocmask`, `signalfd`, `signalfd4`, `signal`, `sync`, `syncfs`, `sync_file_range`, `timer_*`, `timerfd_*`, `ioprio_get`, `ioprio_set`, `alarm`, and architecture-specific aliases.

Netlink sockets are allowed except for audit netlink sockets (`socket(AF_NETLINK, *, NETLINK_AUDIT)`), which access the kernel audit subsystem; `NETLINK_ROUTE` and `NETLINK_NETFILTER` remain available for interface, routing and firewall management.

The optional pprof server (`PPROF_ENABLED=on`) works under this profile: all its endpoints (`/debug/pprof/`, `cmdline`, `profile`, `symbol`, `trace`, `allocs`, `block`, `goroutine`, `heap`, `mutex` and `threadcreate`) were tested on amd64 with the profile, including CPU and execution-trace profiling.

Custom commands configured with `VPN_COMMAND_UP` / `VPN_COMMAND_DOWN`, port-forwarding commands or `/iptables/post-rules.txt` run under the same seccomp filter.
Commands that require the excluded syscalls will fail with `ENOSYS`.
If you need additional syscalls, copy `seccomp.json` and add their names to its `syscalls` allowlist, or start from the container runtime's default seccomp profile.
