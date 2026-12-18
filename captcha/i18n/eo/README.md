# captcha

Biblioteko por generado kaj kontrolo de rekapĉoj per lumfluaj partikloj kaj punkta elektado, samtempe subtenanta celojn Native, Wasm, Wasm-GC kaj JS.

La defia bildo estas rendervenigata kiel dinamika WebP-animaĵo; interne ĝi dependas de [webp](https://github.com/anydb-run/api/tree/main/webp) por perda animaĵa kodado, kaj per determinisma ŝlosila derivado de [blake3](https://github.com/anydb-run/api/tree/main/blake3) kaj pseŭdohazarda fluo de WyRand ĝi garantias, ke la senstata trafita regiono kaj la Rust-implemento kongruas po ĉiu koordinato.

## Ekzemplo de uzado

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generu rekapĉon, rendervenigu interaktivajn indikojn kaj asinkrone konservu kaj kontrolu la klikojn de la uzanto:

```moonbit
// Sen-I/O-pura funkcio (taŭga kiam la gastiganto mem regas asinkronan konservadon)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// La gastiganto asinkrone skribas en la konservilon kaj atomige forigas seed dum kontrolo, poste komparas la klikajn koordinatojn
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asinkrona Store-metodo (subtenas suspendadon de koroj por konekti al malantaŭa konservilo)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generu defion kaj asinkrone skribu ĝin en store (kun sekunda eltempo de ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips enhavas ordigitajn SVG-indikajn figurojn, ch.rounds[0].webp estas dinamika WebP-bajta fluo

// Dum kontrolo aktivigiĝas atomiga del(seed)-konsumo; post validigo la semo nuligiĝas
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Uzu sendependan funkcion por dedukti la trafitan regionon aŭ generi unu-rondan defion:

```moonbit
// Nur deduktu la kontrolajn punktojn, ne rendervenigu bildon
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Sendepende rendervenigu la interaktivan figuron kaj dinamikan WebP-on por la specifita rondo
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Priskribo de interfaco

### Kontrakto de asinkrona konservilo

- `Store`: trajto por asinkrona unufoja konservado de defia stato per koroj, inkluzive de `async fn put(Self, Bytes, ttl_s~ : Int32)` (skribas la semon kun sekunda eltempo) kaj `async fn del(Self, Bytes) -> Bool` (atomige forigas kaj returnas ĉu la semo estis valida)
- `MemStore(max_entries?, now_ms?)`: referenca implemento de `Store` per memoro-mapebleco, subtenanta maksimuman nombron da eroj kaj propran horloĝan revenvokon

### Enirpunktoj por generado kaj kontrolo

- `Config` / `Config::default()`: agordas la larĝon kaj altecon de la kanvaso, la kodokvaliton, la eltempojn, la nombron de rondoj kaj la trafan toleremon
- `create_challenge(cfg, salt, seed)`: sen-I/O-pura funkcio, kiu generas `Challenge` enhavantan ĉiujn rondojn
- `verify_clicks(cfg, salt, seed, clicks)`: sen-I/O-pura funkcio, kiu kontrolas la klikajn koordinatojn kaj la trafostaton de rondaj regionoj sen kroma alokado
- `Captcha(store, salt, config?)`: ligas la deploian salton `salt`, opcian agordon `Config` kaj la konservilan malantaŭon, kaj kontrolas la parametrojn
- `Captcha::create_with_seed(seed)`: asinkrone generas `Challenge` kaj skribas ĝin en `store` per `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: aktivigas atomigan `del(seed)`-konsumon kaj kontrolas la klikajn koordinatojn
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: per determinisma aranĝa algoritmo returnas ĉiujn `Target`-ojn (centroj kaj trafaj radiusoj) kaj decidas ĉu koordinato trafas
- `generate_round(cfg, salt, seed, round_idx)`: sendepende rendervenigas la bildon de unu `Round` kaj SVG-indikojn

### Konstantoj kaj eraroj

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: limoj por la longo de salto, la longo de semo, la defaŭlta daŭro, la defaŭlta maksimuma nombro de kaŝitaj semoj kaj la maksimuma nombro de rondoj
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; disponigas metodon `message()`

## Arkitektura dezajno

- Determinisma kriptografia derivado: uzas `hash_uint64_block` de [blake3](https://github.com/anydb-run/api/tree/main/blake3) por sen alokado derivi semojn en skalaraj registroj, kaj kun `WyRand` garantias kongruon de trafaj koordinatoj inter diversaj malantaŭoj
- Ĉiel-lumfonaĵo kaj partikla amasprilaborado: por la partikla distribuo oni antaŭkalkulas sinusajn kaj kosinusajn fazkomponentojn per strukturaĵa arano; la Native-malantaŭo akcelas per C/SIMD-ekstendoj la ĉiel-luman desegnadon kaj senbranĉan miksan oblikvigon de lumflagoj per ARM64 NEON kaj x86_64 AVX2, dum la aliaj malantaŭoj rulas skalaran aŭ SWAR-padon kaj forigas nevideblajn regionojn laŭ la envolba skatolo

## Rendimento-testoj

${ ./bench.md }

La benchmark-programo kaj la agordo por tempa profilado troviĝas en [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
