# hix/bench

Rangkaian pengujian benchmark mikro dan kinerja penjadwalan ujung ke ujung untuk kerangka kerja RPC `hix`, mencakup pengekodan/penyahkodean protokol wire, pengekodan Cookie, dan distribusi permintaan konkuren di sisi server, yang dibandingkan dengan implementasi referensi `hix` asli Rust.

Komponen inti dapat dilihat di [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), dan [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Cara Menjalankan

Jalankan benchmark rilis di bawah Native atau Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Jalankan seluruh rangkaian benchmark untuk Native, Wasm-GC, dan grup kontrol Rust, lalu tampilkan ringkasan:

```bash
bun ./hix/bench/script/run.js
```

## Item Evaluasi

- `frame_encode_16` / `frame_encode_into_16`: pengekodan independen untuk bingkai respons massal dan pengekodan dengan penggunaan ulang buffer
- `frame_decode_16` / `frame_decode_view_16`: penyahkodean lengkap untuk bingkai respons massal dan penelusuran view tanpa penyalinan
- `call_li_roundtrip_8`: pengekodan/penyahkodean `icode` untuk permintaan massal `CallLi` serta verifikasi parameter bolak-balik
- `b64url_roundtrip_64`: daya hasil pengekodan/penyahkodean base64url untuk Cookie perangkat
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: penjadwalan ujung ke ujung untuk satu panggilan unary, panggilan massal konkuren, dan pengiriman streaming di sisi server
- `cookie_i_existing`: waktu tempuh tautan RPC lengkap dengan middleware `CookieI` dipasang dan Cookie perangkat yang sah dibawa
