# http/bench

Grunnþættir HTTP-samskiptareglunnar, millihugbúnaðarleiðir og örviðmótaseytta fyrir línuröðuða HTTP/1.1-þjónustu, sem mælir tíma sem tekur að greina höfuð, beina leið og vinna tengingar í minnisrási.

Fellur undir [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) og [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); samanburður á raunhæfu loopback TCP er að finna í [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Hvernig keyrt er

Keyrið örviðmót fyrir HTTP á minnisstigi með Native eða Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Keyrið örviðmót fyrir Native og Wasm-GC ásamt loopback TCP-samanburðarprófi með einum smelli:

```bash
bun ./http/bench/script/run.js
```

## Matsefni

- `headers_get_set_64`: Óháð stefraháttinum – fyrirspurnir, stillingar og eyðing á `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` sækir tiltekinn reit úr `Cookie`-höfuði með mörgum lykil-gildipörum
- `router_mw_put_16`: `Router` beinir `PUT`-umferð um millihugbúnaðarstak `Cors`, `RealIp` og `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` vinnur línuröðuðar `GET`- og `PUT`-beiðnir í HTTP/1.1 yfir minnisrás
