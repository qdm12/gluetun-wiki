# Metrics options

## Environment variables

💁 The following environment variables are all optional.

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `METRICS_TYPE` | `noop` | `noop` or `prometheus` | Type of metrics service to run. Set to `prometheus` to serve metrics over HTTP |
| `METRICS_PROMETHEUS_LISTENING_ADDRESS` | `:9090` | Valid listening address | Listening address of the Prometheus HTTP server. For example set it to `127.0.0.1:9090` and publish the port to only allow access from the container host |

## Available metrics

The metrics are served in the Prometheus text format, on any path of the server, for example `http://127.0.0.1:9090/metrics`. Only the traffic going through the VPN network interface is measured, with an `interface` label:

- `gluetun_tun_rx_bytes_total`: cumulative number of bytes received over the VPN network interface
- `gluetun_tun_tx_bytes_total`: cumulative number of bytes sent over the VPN network interface
