# hix/bench

Conjunt de proves de microbenchmark i rendiment de la programació d'extrem a extrem del framework RPC `hix`, que inclou la codificació i descodificació del protocol de fil, la codificació de cookies i la distribució de sol·licituds concurrents al servidor, i que es compara amb la implementació de referència nativa de Rust `hix`.

Els components principals es troben a [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) i [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Com executar-ho

Executeu el benchmark de release en Native o Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Executeu el conjunt complet de benchmarks en Native, Wasm-GC i el grup de control de Rust i en mostreu el resum:

```bash
bun ./hix/bench/script/run.js
```

## Elements d'avaluació

- `frame_encode_16` / `frame_encode_into_16`: codificació independent de trames de resposta en lots i codificació amb reutilització de búfers
- `frame_decode_16` / `frame_decode_view_16`: descodificació completa de trames de resposta en lots i recorregut de vistes sense còpia
- `call_li_roundtrip_8`: codificació i descodificació de l'`icode` de sol·licituds en lots de `CallLi` i anada i tornada de validació de paràmetres
- `b64url_roundtrip_64`: rendiment de codificació i descodificació base64url de la cookie del dispositiu
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: programació d'extrem a extrem d'una crida unària, de crides concurrents en lots i d'enviaments en flux del servidor
- `cookie_i_existing`: temps de la cadena RPC completa amb el middleware `CookieI` muntat i una cookie de dispositiu vàlida
