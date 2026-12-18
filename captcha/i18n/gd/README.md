# captcha

Lìbhrarrachd gineadh is dearbhaidh càradh-cinneadaidh le puingean gràinean solais, a' toirt taic aig an aon àm do chinn-uidhe Native, Wasm, Wasm-GC is JS。

Thèid ìomhaigh an dhùbhlan a thaisbeanadh mar dhealbh-dhealbh WebP dinimigeach; tha e an urra gu h-àrd-rèir ri [webp](https://github.com/anydb-run/api/tree/main/webp) airson còdachadh beòthachaidh le call, agus tro [blake3](https://github.com/anydb-run/api/tree/main/blake3) gus iuchair a dh'erivadh gu cinnteach còmhla ri sruth fìor-shuaimhneach WyRand, gus dèanamh cinnteach gu bheil raointean buailidh gun staid co-ionnan ris an dearbh chur-a-steach Rust gach co-chomharran。

## Eisimpleir cleachdaidh

Cuir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Gineadh càradh-cinneadaidh, taisbeanadh comharran eadar-ghnìomhach, agus cumail suas gu pèirsinneach is dearbhadh briogadh an neach-cleachdaidh gu h-àrd-rèir:

```moonbit
// Modh gnìomh glan gun I/O (freagarrach nuair a tha an t-ostair a' smachdachadh stòradh àrd-rèir fhèin)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Sgrìobh an t-ostair gu stòras gu h-àrd-rèir, sguab às an seed gu h-atomach rè dearbhaidh, an uair sin coimeas co-chomharran a' bhrùthaidh
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Modh Store àrd-rèir (a' toirt taic do chur-siostam coroutine a bhith a' ceangal ri stòras cùil)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Gineadh dùbhlan is sgrìobhadh gu h-àrd-rèir chun an store (le ùine-expireadh ìre-shèigeanach ttl_s~)
let ch = cap.create_with_seed(seed)
// Tha ch.rounds[0].tips nan grafaigean comharrachaidh SVG òrdaichte, agus tha ch.rounds[0].webp na shruth bhìodan WebP dinimigeach

// Rè dearbhaidh, thèil del(seed) atomach a thionndadh gus a chleachdadh; an dèidh dearbhaidh, thèil an t-seid a dhì-thòiseachadh
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Cleachd gnìomhan fa leth gus an raon buailidh a thomhas no dùbhlan aon-ròn a gheinn:

```moonbit
// Dìreach tomhas puingean dearbhaidh, gun thaisbeanadh ìomhaigh
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Taisbeanadh fa leth grafaigean eadar-ghnìomhach is WebP dinimigeach airson ròn sònraichte
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Mìneachadh eadar-aghaidh

### Cùmhnant stòraidh àrd-rèir

- `Store`: Feart stòraidh staid dhùbhlan aon-ùine àrd-rèir le coroutine, a' gabhail a-steach `async fn put(Self, Bytes, ttl_s~ : Int32)` (sgrìobhadh an t-seid is ùine-expireadh ìre-shèigeanach) agus `async fn del(Self, Bytes) -> Bool` (sguabadh às atomach is tilleadh a bheil an seed dligheach)
- `MemStore(max_entries?, now_ms?)`: Cruth-amaideachaidh iomraidh `Store` a mhapaicheas don chuimhne, a' toirt taic do sheasamh as àirde nam prìomhachan is call-a-steach cloc custom

### Puingean-tòiseachaidh gineadh is dearbhaidh

- `Config` / `Config::default()`: Ràitheachadh leud is àirde an chànais, càileachd còdachaidh, ùine-expireadh, àireamh nan rònan is foillseachadh buailidh
- `create_challenge(cfg, salt, seed)`: Gnìomh glan gun I/O a gheineas `Challenge` a tha a' gabhail a-steach a h-uile ròn
- `verify_clicks(cfg, salt, seed, clicks)`: Gnìomh glan gun I/O, dearbhadh co-chomharran brùthaidh is staid buailidh nan raointean-cearclach gun leasachadh a bharrachd
- `Captcha(store, salt, config?)`: Ceangail an t-salainn cur-chur `salt`, roghainneil `Config` is cùl-stòras, agus dearbh na paramadairean
- `Captcha::create_with_seed(seed)`: Gineadh `Challenge` gu h-àrd-rèir is sgrìobhadh chun an `store` tro `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: Tionndail call `del(seed)` atomach is dearbh co-chomharran a' bhrùthaidh
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: A rèir algairim rèiteachaidh chinnteach, tilleadh a h-uile `Target` (meadhan cearcall is radius buailidh) is dearbhadh a bheil co-chomharran taobh a-staigh
- `generate_round(cfg, salt, seed, round_idx)`: Taisbeanadh fa leth ìomhaigh `Round` aon-ròin is comharrachadh SVG

### Cunbhalan is mearachdan

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Feadhainn airson salainn, seed, ùine-ghnìomhachd àbhaisteach, àireamh as àirde de sheidean stòraichte gu àbhaisteach is cuingealachadh àireamh nan rònan
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; a' toirt seachad modh `message()`

## Dealbhadh ailtireachd

- Derivadh crioptachaidh cinnteach: Cleachd `hash_uint64_block` bho [blake3](https://github.com/anydb-run/api/tree/main/blake3) gus seed a dh'erivadh gun leasachadh ann an clàran scalar, còmhla ri `WyRand` gus dèanamh cinnteach gu bheil co-chomharran buailidh co-ionann thar nan cùl-stòran
- Cùl-raon solais-nàdarrach is giullachd-bhuidheann gràinean: Airson sgaoileadh nan gràinean, thèil co-phàirtean ceàrnachais is sinusachd a ro-àireamhachadh ann an clàran de structaran; anns a' chùl-stòras Native, thèil C/SIMD a chleachdadh gus tarraing solais-nàdarrach ARM64 NEON is x86_64 AVX2 a luathachadh, a bharrachd air co-mheasgachadh gun sgàinidhean airson spotan solais; anns na cùl-stòran eile, thèil slighean scalar no SWAR a ruith agus thèil raointean nach fhaicear a chur às a rèir na bogsa-mhullach

## Deuchainn coileanaidh

${ ./bench.md }

Faicear rèiteachadh a' phrògraim benchmark is mìneachadh ùine-cleachdaidh ann an [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench)。
