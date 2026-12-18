# captcha

Bókaraðgerð til myndunar og staðfestingar smellisstaðfestingarkóða með ljóseindum, sem jafnframt styður markmiðin Native, Wasm, Wasm-GC og JS.

Áskorunarmyndin er endurgerð sem hreyfimynd í WebP-formi. Innan við er treyst á [webp](https://github.com/anydb-run/api/tree/main/webp) til tapvaldar kóðunar hreyfimyndar, en [blake3](https://github.com/anydb-run/api/tree/main/blake3) er notað til ákvarðanlegrar lyklaútleiðslu ásamt WyRand-gervihandahófsstreymi til að tryggja að ástandslaust höggsvæði séi hnit-fyrir-hnit samkvæmt Rust-samsetningunni.

## Dæmi um notkun

Innleið í `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Mynda staðfestingarkóða, endurgera gagnvirka leiðbeiningar og ósamhliða varanlega geyma og staðfella smelli notenda:

```moonbit
// ÓI/O-hrein fallaaðferð (hentug þegar gestkerfið stýrir sjálft ósamhliðri geymslu)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Gestkerfið skrifar ósamhliða í geymslu, eyðir seed að atómum við staðfestingu og athugar síðan smellhnitin
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Ósamhliða Store-aðferð (styður hættu samþættra ferla og tengingu við bakenda-geymslu)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Mynda áskorun og skrifa ósamhliða í store (með ttl_s~ sekúndna útrunartíma)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips inniheldur röðaðar SVG-leiðbeiningamyndir, en ch.rounds[0].webp er hreyfimyndarstreymi í WebP-formi

// Við staðfestingu er atómleg del(seed)-neytun keyrt; eftir staðfestingu er seed gert ógilt
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Notað sjálfstæð föll til að ákvarða höggsvæði eða mynda eina umferð af áskorun:

```moonbit
// Ákvarða aðeins staðfestingarstaði án myndarendurgerðar
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Endurgera sjálfstætt gagnvirka mynd og hreyfimynd í WebP-formi fyrir tiltekna umferð
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Skýring á viðmótum

### Samningur um ósamhliða geymslu

- `Store`: Eiginleiki ósamhliðrar geymslu fyrir eina áskorun með samþættum ferlum, sem inniheldur `async fn put(Self, Bytes, ttl_s~ : Int32)` (skrifar seed og útrunartíma í sekúndum) og `async fn del(Self, Bytes) -> Bool` (eyðir að atómum og skilar hvort seed sé gilt)
- `MemStore(max_entries?, now_ms?)`: Minnisvarpað `Store`-viðmiðunaráferð sem styður hámarksfjölda færsla og sérsniðin klukkutímaafturköll

### Inngangur að myndun og staðfestingu

- `Config` / `Config::default()`: Stillir breidd og hæð teiknivettvangs, gæði kóðunar, útrunartíma, fjölda umferða og leyfilegt frávikið fyrir högg
- `create_challenge(cfg, salt, seed)`: ÓI/O-hreint fall sem myndar `Challenge` sem inniheldur allar umferðir
- `verify_clicks(cfg, salt, seed, clicks)`: ÓI/O-hreint fall sem staðfestir smellhnit og höggsvæði án frekari úthlutana
- `Captcha(store, salt, config?)`: Bindur innleiðisalt `salt`, valfrjálsa stillingu `Config` og geymslubakenda og staðfestir inntakseiginleika
- `Captcha::create_with_seed(seed)`: Myndar `Challenge` ósamhliða og skrifar það í `store` með `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: Kallar á atómlega `del(seed)`-neytun og staðfestir smellhnitin
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Skilar öllum `Target` (miðjum og högggeislum) samkvæmt ákvarðanlegri raðunaraðferð og metur hvort hnit hitti mark
- `generate_round(cfg, salt, seed, round_idx)`: Endurgerir sjálfstætt mynd og SVG-leiðbeiningar fyrir eina `Round`-umferð

### Fastar og villur

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Saltlengd, seed-lengd, sjálfgefinn útrunartími, sjálfgefið hámark geymdra seed og hámarksmörk umferða
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, með `message()`-aðferð

## Arkitektúr

- Ákvarðanleg lyklaútleiðsla: Notað er `hash_uint64_block` úr [blake3](https://github.com/anydb-run/api/tree/main/blake3) til að leiða út seed án úthlutana í skalar skrásetningum, ásamt `WyRand` til að tryggja samkvæmi höggsvæða milli bakenda
- Himinljósabakgrunnur og hagræðing eindarhópa: Fyrir dreifingu eindanna eru forreiknaðar sinus- og cosinus-hlutar í strúktúraröðum. Native-bakendur hraða himinljósmyndun og greiningu á birtum án greininga með C/SIMD-útvíkkunum fyrir ARM64 NEON og x86_64 AVX2, en aðrir bakendur keyra skalar- eða SWAR-leiðir og útiloka ósýnileg svæði með umlykjandi kassa

## Afkastamælingar

${ ./bench.md }

Tilfelli og tímagreiningarstillingar til viðmiðunarprófanna má finna í [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
