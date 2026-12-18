# hix/bench

Suite di microbenchmark e test delle prestazioni di scheduling end-to-end per il framework RPC `hix`, che copre la codifica/decodifica del protocollo wire, la codifica dei cookie e la distribuzione delle richieste concorrenti lato server, con confronto rispetto all'implementazione di riferimento nativa in Rust `hix`.

Per i componenti principali, fare riferimento a [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) e [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Modalità di esecuzione

Eseguire i benchmark in release su Native o Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Eseguire l'intera suite di benchmark su Native, Wasm-GC e gruppo di controllo Rust, generando un riepilogo:

```bash
bun ./hix/bench/script/run.js
```

## Progetti di valutazione

- `frame_encode_16` / `frame_encode_into_16`: codifica indipendente dei frame di risposta in batch e codifica con riutilizzo del buffer
- `frame_decode_16` / `frame_decode_view_16`: decodifica completa dei frame di risposta in batch e iterazione tramite view senza copia
- `call_li_roundtrip_8`: codifica/decodifica `icode` per richieste batch `CallLi` e validazione dei parametri in andata e ritorno
- `b64url_roundtrip_64`: throughput di codifica/decodifica base64url per i cookie del dispositivo
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: scheduling end-to-end per una singola chiamata unaria, chiamate batch concorrenti e push in streaming lato server
- `cookie_i_existing`: latenza dell'intero percorso RPC con middleware `CookieI` montato e cookie del dispositivo valido
