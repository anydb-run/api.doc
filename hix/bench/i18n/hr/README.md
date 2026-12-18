# hix/bench

`hix` okvir za RPC mikrobencmarkove i komplet testova performansi end-to-end zakazivanja, koji obuhvaća kodiranje i dekodiranje linijskog protokola, kodiranje Cookieja te distribuciju istodobnih zahtjeva na poslužitelju, uz usporedbu s izvornom referentnom implementacijom `hix` u Rustu.

Glavne komponente potražite u [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) i [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Način pokretanja

Pokretanje release bencmarkova u Native ili Wasm-GC okruženju:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Pokretanje kompletnog skupa bencmarkova za Native, Wasm-GC i kontrolnu skupinu u Rustu te izlazak sažetka:

```bash
bun ./hix/bench/script/run.js
```

## Testirani projekti

- `frame_encode_16` / `frame_encode_into_16`: zasebno kodiranje serije okvira odgovora i kodiranje uz ponovnu uporabu predmemorije
- `frame_decode_16` / `frame_decode_view_16`: potpuno dekodiranje serije okvira odgovora i pregled prikaza bez kopiranja podataka
- `call_li_roundtrip_8`: kodiranje/dekodiranje `icode` za seriju zahtjeva `CallLi` te povratni test provjere parametara
- `b64url_roundtrip_64`: propusnost kodiranja/dekodiranja uređajnog Cookieja u formatu base64url
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: end-to-end zakazivanje pojedinačnog unary poziva, istodobnih grupnih poziva i poslužiteljskog strujnog slanja
- `cookie_i_existing`: ukupno vrijeme izvršavanja cijelog RPC lanca uz montirani `CookieI` middleware i valjani uređajni Cookie
