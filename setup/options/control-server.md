# Control server options

## Environment variables

💁 The following environment variables are all optional.

This is to configure the [HTTP Control server](../advanced/control-server.md).

| Variable | Default | Choices | Description |
| --- | --- | --- | --- |
| `HTTP_CONTROL_SERVER_ADDRESS` | `:8000` | Valid listening address | Listening address for the HTTP control server |
| `HTTP_CONTROL_SERVER_LOG` | `on` | `on` or `off` | Enable logging of HTTP requests |
| `HTTP_CONTROL_SERVER_AUTH_CONFIG_FILEPATH` | | Valid path | Path to a TOML file containing authentication configuration |
| `HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE` | `{}` | Valid JSON object | Role to apply to the routes which no role of the authentication configuration file matches, for example `{"auth":"apikey","apikey":"myapikey"}`. Set it to `{"auth":"none"}` to have no authentication at all, which is highly discouraged since all routes require authentication since Gluetun `v3.42.0`. See [authentication](../advanced/control-server.md#authentication) |
| `HTTP_CONTROL_SERVER_CORS_ALLOWED_ORIGINS` | | Comma separated list of origins, or `*` | Origins of web pages [allowed to use the control server from a browser](../advanced/control-server.md#use-from-a-web-page) |
