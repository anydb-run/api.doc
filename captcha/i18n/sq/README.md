# captcha

Bibliotekë për gjenerimin dhe verifikimin e CAPTCHA-ve me grimca drite, e cila mbështet njëkohësisht objektivat Native, Wasm, Wasm-GC dhe JS.

Imazhi i sfidës renderohet si animacion dinamik WebP; brenda përdoret [webp](https://github.com/anydb-run/api/tree/main/webp) për kodimin me humbje të animacionit, ndërsa [blake3](https://github.com/anydb-run/api/tree/main/blake3) nxjerr në mënyrë deterministicë çelësin dhe rrjedha pseudorastësore WyRand garanton që zona e goditjes pa gjendje të jetë e njëjtë me implementimin në Rust për çdo koordinatë.

## Shembull përdorimi

Importohet në `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Gjeneroni CAPTCHA-n, renderoni udhëzimet ndërvepruese dhe ruani asinkronisht si dhe verifikoni klikimet e përdoruesit:

```moonbit
// Mënyrë pa I/O, si funksion i pastër (e përshtatshme kur hosti e kontrollon vetë ruajtjen asinkrone)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Hosti shkruan asinkronisht në depozitë, e fshin seed-in në mënyrë atomike gjatë verifikimit dhe më pas kontrollon koordinatat e klikimit
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Mënyrë me Store asinkron (mbështet pezullimin e korutinave për integrim me depozitën e backend-it)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Gjeneroni sfidën dhe shkruajeni asinkronisht në store (me skadim pas ttl_s~ sekondash)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips përmban grafikët udhëzues SVG me radhë, ndërsa ch.rounds[0].webp përmban rrjedhën e byte-ave WebP dinamik

// Gjatë verifikimit aktivizohet fshirja atomike del(seed) për konsumim dhe seed-i revokohet pas verifikimit
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Përdorni funksione të pavarura për të nxjerrë zonën e goditjes ose për të gjeneruar një raund sfide:

```moonbit
// Nxirrni vetëm pikat e verifikimit, pa renderuar imazhin
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderoni në mënyrë të pavarur grafikët ndërveprues dhe WebP-në dinamike të një raundi të caktuar
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Dokumentimi i ndërfaqes

### Kontrata e depozitës asinkrone

- `Store`: karakteristikë e ruajtjes së gjendjes së sfidës njëherëshe, asinkrone dhe me korutina, që përfshin `async fn put(Self, Bytes, ttl_s~ : Int32)` (shkruan seed-in dhe kohën e skadimit në sekonda) dhe `async fn del(Self, Bytes) -> Bool` (fshin atomikisht dhe kthen nëse seed-i ishte i vlefshëm)
- `MemStore(max_entries?, now_ms?)`: implementim referues i `Store`-it me hartim në memorie, që mbështet kufirin maksimal të hyrjeve dhe një callback të personalizuar për orën

### Pikat hyrëse për gjenerimin dhe verifikimin

- `Config` / `Config::default()`: konfiguroni gjerësinë dhe lartësinë e kanavacës, cilësinë e kodimit, kohën e skadimit, numrin e raundeve dhe tolerancën e goditjes
- `create_challenge(cfg, salt, seed)`: funksion i pastër pa I/O që gjeneron `Challenge`-n me të gjitha raundet
- `verify_clicks(cfg, salt, seed, clicks)`: funksion i pastër pa I/O që verifikon pa alokim shtesë koordinatat e klikimeve dhe gjendjen e goditjes së zonave rrumbullake
- `Captcha(store, salt, config?)`: lidh salt-in e depërtimit `salt`, konfigurimin opsional `Config` dhe backend-in e depozitës, duke verifikuar parametrat
- `Captcha::create_with_seed(seed)`: gjeneron asinkronisht `Challenge`-n dhe e shkruan në `store` me `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: aktivizon thirrjen atomike `del(seed)` për konsumim dhe verifikon koordinatat e klikimit
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: kthejnë të gjitha `Target`-et (qendrat dhe rrezat e goditjes) sipas algoritmit determinist të vendosjes dhe kontrollojnë nëse një koordinatë bie brenda
- `generate_round(cfg, salt, seed, round_idx)`: renderon në mënyrë të pavarur imazhin e `Round`-it dhe udhëzimet SVG të një raundi

### Konstante dhe gabime

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: kufizime për salt-in, seed-in, afatin parazgjedhor të vlefshmërisë, numrin maksimal parazgjedhor të seed-ëve të ruajtur dhe numrin maksimal të raundeve
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; ofron metodën `message()`

## Projektimi i arkitekturës

- Nxjerrje deterministe kriptografike: përdoret `hash_uint64_block` e [blake3](https://github.com/anydb-run/api/tree/main/blake3) për të nxjerrë seed-in brenda regjistrave skalarë pa alokim; bashkë me `WyRand`, kjo garanton njëjtësinë e koordinatave të goditjes ndërmjet backend-ëve të ndryshëm
- Sfondi me dritë dhe përpunimi në grupe i grimcave: shpërndarja e grimcave përdor një strukturë të parallogaritur të përbërësve të fazës së sinusit dhe kosinusit. Backend-i Native përshpejton me zgjerime C/SIMD vizatimin e dritës me ARM64 NEON dhe x86_64 AVX2, si dhe mbivendosjen pa degëzim të njollave të dritës; backend-et e tjera ekzekutojnë rrugët skalare ose SWAR dhe heqin sipas kutisë mbështjellëse zonat e padukshme

## Vlerësimi i performancës

${ ./bench.md }

Programi i referencës dhe konfigurimi i analizës së kohës gjenden te [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
