# demo/db

A database and cache probe adapter library across `native`, `wasm`, and `wasm-gc` targets, designed to eliminate duplicated connection code between CLI local services and edge function entry points.

It registers PostgreSQL and Valkey peer connection and probe implementations into [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), keeping the core business package free of any database client dependency.

## Usage and Interface

After importing into the host entry package's `moon.pkg`, register once during the service startup phase:

```moonbit
// Register database and cache probe hooks during service initialization
@demo_db.register()

// You can also pass a connection string (supporting comma-separated multi-peer node addresses) to run a probe
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Interface return value conventions are as follows:

- Returns `"skipped"` when the input is empty or all items are blank

- Iterates through all peer nodes in sequence, calling `@pg.PeerClient::connect` (executing `SELECT version()`) or `@vk.PeerClient::connect` (executing `@vk.ping`); if the first node is unreachable, it automatically falls through to subsequent nodes

- A successful probe returns `"ok: <server response text>"`, while a failure returns `"err: <error message>"`

Additional connection parameters (such as TLS, timeout, and authentication) are reused from the URI parsers in [pg](https://atomgit.com/anydb/api/tree/main/pg) and [vk](https://atomgit.com/anydb/api/tree/main/vk).
