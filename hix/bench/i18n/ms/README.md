# hix/bench

Kit ujian penanda aras mikro rangka kerja RPC `hix` dan penjadualan hujung ke hujung, merangkumi pengekodan/nyahkodan protokol wayar, pengekodan Cookie dan pengagihan permintaan serentak di bahagian pelayan, serta perbandingan dengan pelaksanaan rujukan `hix` asli Rust.

Komponen teras boleh didapati di [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) dan [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Cara menjalankan

Jalankan penanda aras mod `release` dalam persekitaran Native atau Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Jalankan keseluruhan set penanda aras untuk Native, Wasm-GC dan kumpulan kawalan Rust, kemudian paparkan ringkasan:

```bash
bun ./hix/bench/script/run.js
```

## Item penilaian

- `frame_encode_16` / `frame_encode_into_16`: pengekodan bebas bingkai respons secara berkelompok dan pengekodan guna semula penimbal
- `frame_decode_16` / `frame_decode_view_16`: nyahkodan penuh bingkai respons secara berkelompok dan penelusuran paparan tanpa salinan
- `call_li_roundtrip_8`: pengekodan/nyahkodan `icode` permintaan berkelompok `CallLi` serta pengesahan parameter hujung ke hujung
- `b64url_roundtrip_64`: daya pemprosesan pengekodan/nyahkodan base64url untuk Cookie peranti
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: penjadualan hujung ke hujung untuk panggilan tunggal, panggilan berkelompok serentak dan penstriman keluar dari pelayan
- `cookie_i_existing`: jumlah masa yang diambil untuk pautan RPC lengkap dengan memasang middleware `CookieI` dan membawa Cookie peranti yang sah
