# demo/native

Ang entry point ng native HTTP backend ng sample application; naglalaan ito ng binary RPC interface routing, captcha endpoint, at suporta sa mga operational parameter ng native process (hindi nagho-host ng static files).

Kapag nagsimula ang service, tinatawag nito ang [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) para irehistro ang detection hook, kaya sa native environment ay pinapatakbo nito ang parehong PostgreSQL at Valkey failover detection logic na katulad ng nasa [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Para sa frontend debugging (hal. `Captcha.hix`), patakbuhin ang `bun dev` sa `~/rs/any/webc` at gamitin kasama ng backend service na ito na naka-listen sa port `18762` (default).

## Mga configuration item

I-control ang listening address at backend connection target gamit ang environment variables:

- `HOST` at `PORT`: ang listening host at port; default ay `127.0.0.1` at `18762`

- `PG_URL` at `VK_URL`: opsyonal na PostgreSQL / Valkey connection string, sinusuportahan ang maraming peer node address na hiwalay gamit ang kuwit

- `REUSE_PORT` at `PIN_CPU`: toggle para sa port reuse at numero ng CPU core para sa binding

- `CTRL_UDS` at `READY_FILE`: path ng control socket at file para sa abiso ng ready port, para sa paghihintay nang sabay-sabay ng mga test script hanggang sa magsimula ang service

## Build at Test

```sh
# I-compile at patakbuhin ang native backend (default na naka-listen sa http://127.0.0.1:18762)
moon run --target native demo/native

# Patakbuhin ang end-to-end test na sumasaklaw sa demo/native at demo/cf
bun test ./demo/test.js
```
