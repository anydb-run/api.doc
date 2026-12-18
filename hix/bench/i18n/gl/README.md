# hix/bench

`hix` Conxunto de microbenchmarks e probas de rendemento de axenciamento de extremo a extremo para o framework RPC, que abrangue a codificación/decodificación do protocolo de liña, a codificación de cookies e a distribución de solicitudes concurrentes no servidor, e compárase coa implementación de referencia nativa en Rust `hix`.

Os compoñentes principais pódense ver en [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) e [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Modo de execución

Executar os benchmarks de release en Native ou Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Executar o conxunto completo de benchmarks en Native, Wasm-GC e o grupo de control de Rust, e xerar un resumo:

```bash
bun ./hix/bench/script/run.js
```

## Proxectos avaliados

- `frame_encode_16` / `frame_encode_into_16`: codificación independente de fotogramas de resposta en lote e codificación reutilizando búfer
- `frame_decode_16` / `frame_decode_view_16`: decodificación completa de fotogramas de resposta en lote e percorrido mediante vistas sen copia
- `call_li_roundtrip_8`: codificación/decodificación de `icode` para solicitudes en lote mediante `CallLi` e validación de parámetros de ida e volta
- `b64url_roundtrip_64`: rendemento de codificación/decodificación base64url de cookies de dispositivo
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: axenciamento de extremo a extremo dunha chamada unaria, chamadas concurrentes en lote e envío por fluxos no servidor
- `cookie_i_existing`: tempo total do enlace RPC completo ao montar o middleware `CookieI` e incluír unha cookie de dispositivo válida
