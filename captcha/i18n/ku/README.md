# captcha

Pirtûkxaneya çêkirin û piştrastkirina kodên rastbîniyê yên bi hilbijartina parçikên ronahiyê, ku di heman demê de armancên Native, Wasm, Wasm-GC û JS piştgirî dike.

Wêneya meydanxwaziyê wekî anîmasyoneke WebP ya dînamîk tê nîşandan; di hundirê xwe de bi [webp](https://github.com/anydb-run/api/tree/main/webp) ve girêdayî ye da ku kodkirina anîmasyona bi windahiyê pêk bîne, û bi [blake3](https://github.com/anydb-run/api/tree/main/blake3) ji bo derxistina mifteyê ya diyarker û herwiha bi herikîna tesadufî ya derewîn a WyRand, piştrast dike ku herêmên rastbîniyê yên bê-dewlemendî li gorî her koordînatê bi pêkanîna Rustê re yek bin.

## Mînakên bikaranînê

Di `moon.pkg` de bixin:

```moonbit
import {
  "anydb/api/captcha",
}
```

Koda rastbîniyê çêkin, nîşanên danûstandinê nîşan bidin, û bi awayekî asînkron klîkên bikarhêner bihêlin û piştrast bikin:

```moonbit
// Awayê fonksiyona paqij bê I/O (ji bo rewşên ku hostê xwe kontrola depoyê ya asînkron dike guncaw e)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Host bi awayekî asînkron di depoyê de dinivîse û di dema piştrastkirinê de seed bi awayekî atomî jê dike, paşê koordînatên klîkê kontrol dike
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Awayê Store-a asînkron (piştgirî dide rawestandina korûtînê û girêdana depoya paşverû)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Meydanxwaziyê çêkin û bi awayekî asînkron nav store binivîse (bi dema derbasbûnê ya ttl_s~ saniyeyan)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips grafîkên nîşana SVG-yê yên rêzkirî ne, ch.rounds[0].webp jî herikîna byte-ên WebP ya dînamîk e

// Di dema piştrastkirinê de xerckirina atomî ya del(seed) tê xebitandin, piştî piştrastkirinê seed tê betal kirin
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Bi fonksiyonên serbixwe herêma rastbîniyê derxin an jî meydanxwaziyeke yek-qonaxî çêkin:

```moonbit
// Tenê xalên piştrastkirinê derxin, nîşandana wêneyê nepêkanîn
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Grafîkên danûstandinê û WebP-ya dînamîk a qonaxa diyarkirî bi serbixwe nîşan bidin
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Şiroveya navberan (API)

### Peymana depokirina asînkron

- `Store`: Taybetmendiya depokirina rewşa meydanxwaziyê ya asînkron û carekê bi korûtînê, ku `async fn put(Self, Bytes, ttl_s~ : Int32)` (nivîsandina seedê û dema derbasbûnê ya saniyeyan) û `async fn del(Self, Bytes) -> Bool` (jêbirina atomî û vegerandina ku seed derbasdar e an na) dihewîne
- `MemStore(max_entries?, now_ms?)`: Pêkanîna referansê ya `Store` ya bi nexşandina bîranînê, ku sînorê herî zêde yê ketiyan û vegerandina saetê ya kesane piştgirî dike

### Xalên destpêkê yên çêkirin û piştrastkirinê

- `Config` / `Config::default()`: Firehî û bilindahîya canvasê, kalîteya kodkirinê, dema derbasbûnê, hejmara qonaxan û toleransa rastbîniyê saz dike
- `create_challenge(cfg, salt, seed)`: Fonksiyoneke paqij bê I/O, `Challenge`-ya hemû qonaxan çêdike
- `verify_clicks(cfg, salt, seed, clicks)`: Fonksiyoneke paqij bê I/O, bêyî veqetandina zêde koordînatên klîkê û rewşa rastbîniya herêmên dorhêlî piştrast dike
- `Captcha(store, salt, config?)`: `salt`-a bicihkirinê, `Config`-a bijarte û depoya paşverû girêdide û parametran piştrast dike
- `Captcha::create_with_seed(seed)`: Bi awayekî asînkron `Challenge` çêdike û bi `put(seed, ttl_s~)` nav `store` dinivîse
- `Captcha::verify(seed, clicks)`: Vekirina xerckirina atomî ya `del(seed)` dest pê dike û koordînatên klîkê piştrast dike
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Bi algorîtmaya diyarker a veavakirinê hemû `Target` (navend û nîveqada rastbîniyê) vedigerîne û diyar dike ka koordînat di nav herêmê de ye an na
- `generate_round(cfg, salt, seed, round_idx)`: Wêneya `Round`-ê ya yek-qonaxî û nîşanên SVG-yê bi serbixwe nîşan dide

### Sabît û xeletî

- `SALT_LEN`、`SEED_LEN`、`DEFAULT_TTL_S`、`DEFAULT_MAX_SEEDS`、`MAX_ROUND`: Sînorên saltê, seedê, dema standard a derbasbûnê, hejmara standard a herî zêde ya seedên depokirî û hejmara herî zêde ya qonaxan
- `CaptchaError`: `InvalidConfig`、`InvalidRound`、`InvalidLength`、`VerifyFail`、`Expired`、`WebpEncode`、`StoreError(String)`; rêbaza `message()` pêşkêş dike

## Sêwirana mîmariyê

- Derxistina mifteyê ya kriptografîk a diyarker: `hash_uint64_block` ya [blake3](https://github.com/anydb-run/api/tree/main/blake3) bi kar tîne da ku di registerên skaler de bêyî veqetandina bîranînê seed derxe; bi `WyRand` re hevaheng dike da ku koordînatên rastbîniyê di navbera depoyên cuda de yek bin
- Paşxaneya ronahiyê û batchkirina parçikan: Ji bo belavbûna parçikan, pêkhateyên fazê yên kosînûs û sînûsê bi pêş hesabkirî di rêza strukturan de tên bikaranîn. Di depoya Native de, berfirehkirinên C/SIMD ji bo xêzkirina ronahiyê ya ARM64 NEON û x86_64 AVX2 û herwiha ji bo hevgirtina xalên ronahiyê bê şax bileztir dikin; depoyên din rêyên skaler an SWAR dixebitînin û li gorî qutiya dorpêçê herêmên nedîtbar jê dibin

## Nirxandina performansê

${ ./bench.md }

Sazkirina bernameya benchmarkê û analîza dema xerckirinê li [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) tê dîtin.
