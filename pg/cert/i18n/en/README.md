# PostgreSQL certificate loader

Use a worker-local pool for dynamic SNI lookups. Bind the normalized hostname as `$1`, index the hostname column and publish both PEM values in the same transaction. The first two columns must contain the leaf-first chain and its matching P-256 private key as text or bytea.

```moonbit
let pool = @pg.Pool(@pg.PoolConfig(db, max_size=8))
defer pool.close()
let loader = @cert.Loader::pooled(pool, "SELECT chain, private_key FROM tls_cert WHERE host = $1")
let tls = @tls.ServerTls::new(loader)
```

Pass `tls: Some(tls)` to the native HTTP server. Additional query parameters follow the hostname. `Loader::new(db, sql)` opens a connection per load. For a single certificate use `@tls.ServerTls::single(loader)` with a query taking only the fixed parameters. An empty result on refresh leaves the active certificate in place until replacement or expiry.
