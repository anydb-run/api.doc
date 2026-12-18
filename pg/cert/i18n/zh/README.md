# PostgreSQL 证书加载器

每个 worker 使用独立连接池。按规范化后的小写域名建立唯一索引，使用 SQL 参数 `$1` 查询。前两列分别是叶证书在前的 PEM 证书链和匹配的 P-256 私钥，支持 text 或 bytea。请在同一事务内发布两者。

```moonbit
let pool = @pg.Pool(@pg.PoolConfig(db, max_size=8))
defer pool.close()
let loader = @cert.Loader::pooled(pool, "SELECT chain, private_key FROM tls_cert WHERE host = $1")
let tls = @tls.ServerTls::new(loader)
```

启动配置使用 `tls: Some(tls)`。其他查询参数排在域名之后。`Loader::new(db, sql)` 每次加载单独建立连接。单证书使用 `@tls.ServerTls::single(loader)`，查询只使用固定参数。刷新时查询结果为空将保留当前证书，直到更新或过期。
