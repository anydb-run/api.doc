# demo/native

The native HTTP backend entry point for the sample application, providing binary RPC interface routing, CAPTCHA endpoints, and support for native process operation and maintenance parameters (does not host static files).

The service calls [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) at startup to register probe hooks, enabling native-environment execution of PostgreSQL and Valkey failover detection logic consistent with [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

For frontend joint debugging (e.g., `Captcha.hix`), run `bun dev` in `~/rs/any/webc` and use it together with this backend service, which listens on port `18762` by default.

## For interactive frontend testing (such as `Captcha.hix`), run `bun dev` in `~/rs/any/webc` alongside this backend on port `18762`.

Control the listening address and backend connection target via environment variables:

- `HOST` and `PORT`: the listening host and port, defaulting to `127.0.0.1` and `18762`

- `PG_URL` and `VK_URL`: optional PostgreSQL / Valkey connection strings, supporting comma-separated peer node addresses

- `REUSE_PORT` and `PIN_CPU`: port reuse toggle and CPU core pinning number

- `CTRL_UDS` and `READY_FILE`: control UDS path and readiness notification file, for test scripts to synchronize on service startup

## Build and Test

```sh
# Compile and start the native backend (listens on http://127.0.0.1:18762 by default)
moon run --target native demo/native

# Run end-to-end tests covering demo/native and demo/cf
bun test ./demo/test.js
```
