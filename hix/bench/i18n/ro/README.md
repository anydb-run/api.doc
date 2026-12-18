# hix/bench

Suită de micro-benchmark-uri pentru framework-ul RPC `hix` și de planificare end-to-end, care acoperă codificarea/decodificarea protocolului de linie, codificarea Cookie-urilor și distribuirea cererilor concurente pe partea de server, comparativ cu implementarea de referință `hix` nativă în Rust.

Componentele principale se găsesc în [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) și [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Mod de rulare

Rulați benchmark-urile de release în Native sau Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Rulați setul complet de benchmark-uri pentru Native, Wasm-GC și grupul de control Rust și afișați un rezumat:

```bash
bun ./hix/bench/script/run.js
```

## Proiecte evaluate

- `frame_encode_16` / `frame_encode_into_16`: codificarea independentă a cadrelor de răspuns în lot și codificarea prin reutilizarea buffer-ului
- `frame_decode_16` / `frame_decode_view_16`: decodificarea completă a cadrelor de răspuns în lot și parcurgerea prin vizualizări fără copiere
- `call_li_roundtrip_8`: codificarea/decodificarea `icode` pentru cereri în lot `CallLi` și verificarea parametrilor în ambele sensuri
- `b64url_roundtrip_64`: debitul de codificare/decodificare base64url pentru Cookie-urile de dispozitiv
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: planificarea end-to-end pentru o singură apelare unară, apeluri în lot concurente și push-uri de flux pe partea de server
- `cookie_i_existing`: timpul total al lanțului RPC complet cu middleware-ul `CookieI` montat și un Cookie de dispozitiv valid atașat
