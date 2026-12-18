# ihash/bench

Şifrələmə ilə əlaqəli olmayan yüksək sürətli həş və açar axını yaradılması üçün etalon dəst; [ihash](https://github.com/anydb-run/api/tree/main/ihash) ilə MoonBit standart kitabxanasındakı `Hasher` və Rust istinad tətbiqi arasındakı məhsuldarlığı müqayisə edir.

## İşəsalma qaydası

Native və ya Wasm-GC altında release etalon testini işlətin:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust nəzarət qrupunu və MoonBit-in platformalararası əhatəli qiymətləndirməsini işlədin:

```bash
bun ./ihash/bench/script/run.js
```

Müqayisə SVG diaqramına nəzər salın və ya onu yaradın, həmçinin performans profilini işlədin:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Qiymətləndirmə maddələri

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: müxtəlif giriş bayt uzunluqlarında `@ihash.hash64` ilə standart kitabxananın `Hasher` alətindən alınan xülasələrin məhsuldarlıq müqayisəsi
- `stream_1m`: `@ihash.Stream::fill` vasitəsilə ardıcıl olaraq 1 MiB saxta təsadüfi açar axını yaratmağın məhsuldarlığı
