# captcha

Kebanyakan penjana dan pengesahan CAPTCHA klik-zarah bercahaya, menyokong sasaran Native, Wasm, Wasm-GC dan JS secara serentak.

Imej cabaran dirender sebagai animasi WebP dinamik, dengan kebergantungan dalaman pada [webp](https://github.com/anydb-run/api/tree/main/webp) untuk pengekodan animasi hilang, serta menggunakan [blake3](https://github.com/anydb-run/api/tree/main/blake3) untuk terbitan kunci deterministik dan aliran rawak pseudo WyRand bagi memastikan kawasan padanan tanpa keadaan selaras dengan pelaksanaan Rust mengikut setiap koordinat.

## Contoh penggunaan

Import dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Jana CAPTCHA, render petunjuk interaktif, simpan secara asinkron dan sahkan klik pengguna:

```moonbit
// Kaedah fungsi tulen tanpa I/O (sesuai untuk senario di mana hos mengawal storan asinkron sendiri)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Hos menulis ke storan secara asinkron, memadam seed secara atomik semasa pengesahan, kemudian menyemak koordinat klik
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Kaedah Store asinkron (menyokong gantung korutin untuk disambungkan ke storan belakang)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Jana cabaran dan tulis ke store secara asinkron (dengan masa luput tahap saat ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips ialah grafik petunjuk SVG tersusun, manakala ch.rounds[0].webp ialah aliran bait WebP dinamik

// Semasa pengesahan, del(seed) dicetuskan untuk penggunaan secara atomik; seed dibatalkan selepas pengesahan
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Gunakan fungsi berasingan untuk menerbitkan kawasan padanan atau menjana cabaran satu pusingan:

```moonbit
// Hanya terbitkan titik pengesahan, tanpa melaksanakan render imej
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Render grafik interaktif dan WebP dinamik untuk pusingan yang ditentukan secara berasingan
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Penerangan antara muka

### Kontrak storan asinkron

- `Store`: Ciri storan keadaan cabaran sekali sahaja secara asinkron dengan korutin, merangkumi `async fn put(Self, Bytes, ttl_s~ : Int32)` (menulis seed dan masa luput tahap saat) serta `async fn del(Self, Bytes) -> Bool` (memadam secara atomik dan mengembalikan sama ada seed tersebut sah)
- `MemStore(max_entries?, now_ms?)`: Pelaksanaan rujukan `Store` berasaskan pemetaan memori, menyokong had maksimum entri dan panggilan balik jam tersuai

### Titik masuk penjanaan dan pengesahan

- `Config` / `Config::default()`: Konfigurasi lebar dan tinggi kanvas, kualiti pengekodan, masa luput, bilangan pusingan dan toleransi padanan
- `create_challenge(cfg, salt, seed)`: Fungsi tulen tanpa I/O yang menjana `Challenge` merangkumi semua pusingan
- `verify_clicks(cfg, salt, seed, clicks)`: Fungsi tulen tanpa I/O yang mengesahkan koordinat klik dan status padanan kawasan bulatan tanpa peruntukan tambahan
- `Captcha(store, salt, config?)`: Mengikat nilai garam pelaksanaan `salt`, konfigurasi pilihan `Config` dan belakang storan, serta mengesahkan parameter
- `Captcha::create_with_seed(seed)`: Jana `Challenge` secara asinkron dan tulis ke `store` melalui `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: Mencetuskan panggilan penggunaan `del(seed)` secara atomik dan mengesahkan koordinat klik
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Mengembalikan semua `Target` (pusat bulatan dan jejari padanan) mengikut algoritma susun atur deterministik, serta menentukan sama ada koordinat tersebut padan
- `generate_round(cfg, salt, seed, round_idx)`: Render imej `Round` dan petunjuk SVG untuk satu pusingan secara berasingan

### Pemalar dan ralat

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Kekangan bagi nilai garam, seed, tempoh sah lalai, bilangan maksimum seed cache lalai dan bilangan pusingan maksimum
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, menyediakan kaedah `message()`

## Reka bentuk seni bina

- Terbitan kriptografi deterministik: Menggunakan `hash_uint64_block` daripada [blake3](https://github.com/anydb-run/api/tree/main/blake3) untuk menerbitkan seed tanpa peruntukan dalam daftar skalar, digabungkan dengan `WyRand` bagi memastikan koordinat padanan selaras merentasi belakang yang berbeza
- Latar belakang cahaya langit dan pemprosesan kelompok zarah: Taburan zarah menggunakan tatasusunan struktur untuk mengira terlebih dahulu komponen fasa sinus dan kosinus. Belakang Native mempercepatkan lukisan cahaya langit serta penindihan tompok cahaya tanpa cabang bagi ARM64 NEON dan x86_64 AVX2 melalui lanjutan C/SIMD; belakang lain pula menjalankan laluan skalar atau SWAR dan menyingkirkan julat yang tidak kelihatan berdasarkan kotak sampul

## Penilaian prestasi

${ ./bench.md }

Program penanda aras dan konfigurasi analisis masa boleh didapati di [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
