# captcha

Llyfrgell cynhyrchu a gwirio mathau prawf clicio gronynnau golau, sy'n cefnogi nodweddion Native, Wasm, Wasm-GC a JS ar yr un pryd.

Tynnir y delwedd her fel animeiddiad WebP dynamig; mae'n dibynnu'n fewnol ar [webp](https://github.com/anydb-run/api/tree/main/webp) i gwblhau codio animeiddiad coll, ac mae'n defnyddio [blake3](https://github.com/anydb-run/api/tree/main/blake3) ar gyfer deilliad allwedd pendant a llif ffug-digonol WyRand i sicrhau bod y rhanbarthau taro heb ddeunydd yn gyson fesul cyfesuryn â'r gweithrediad Rust.

## Enghraifft defnydd

Ymgorfforwch yn `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Cynhyrchwch y math prawf, tynnwch y cyfarwyddiadau rhyngweithiol ac yn anghyfartal cadw a gwirio cliciau'r defnyddiwr:

```moonbit
// Ffordd swyddogaeth bur heb I/O (addas pan fydd y gwesteiwr yn rheoli storio anghyfartal ei hun)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Ysgrifennwch yn anghyfartal i'r storfa, dilewch y seed yn atomig wrth wirio, ac yna gwiriwch y cyfesurynnau clic
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Ffordd Store anghyfartal (cynorthwyo gorymdwyol corutin i gysylltu â storfa gefndir)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Cynhyrchwch y her ac ysgrifennwch yn anghyfartal i'r store (gyda thtl_s~ eiliad o amser dod i ben)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips yw'r graffeg awgrymiadol SVG trefnus, ch.rounds[0].webp yw'r llif baitiau WebP dynamig

// Wrth wirio, mae'n sbarduno del(seed) atomig i'w fwyta, ac mae'n dadfer y seed ar ôl y prawf
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Defnyddiwch swyddogaethau annibynnol i ddeillio'r rhanbarthau taro neu gynhyrchu her un rownd:

```moonbit
// Dim ond y pwyntiau gwirio y deillir, heb dynnu'r delwedd
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Tynnwch yn annibynnol y graffeg rhyngweithiol a'r WebP dynamig ar gyfer y rownd benodol
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Esboniad o'r rhyngwynebau

### Contract storio anghyfartal

- `Store`: nodwedd storio cyflwr her unwaith anghyfartal corutin, gan gynnwys `async fn put(Self, Bytes, ttl_s~ : Int32)` (ysgrifennu'r seed a'r amser dod i ben eiliadol) ac `async fn del(Self, Bytes) -> Bool` (dileu'n atomig a dychwelyd a oedd y seed yn ddilys)
- `MemStore(max_entries?, now_ms?)`: gweithrediad cyfeiriadol o `Store` yn y cof, sy'n cefnoga uchafswm nifer y cofnodion ac adalw cloc addasol

### Mynedfaoedd cynhyrchu a gwirio

- `Config` / `Config::default()`: gosodwch led a uchder y canvas, ansawdd codio, amser dod i ben, nifer y rowndiau a gwyriad taro
- `create_challenge(cfg, salt, seed)`: swyddogaeth bur heb I/O, sy'n cynhyrchu `Challenge` sy'n cynnwys pob rownd
- `verify_clicks(cfg, salt, seed, clicks)`: swyddogaeth bur heb I/O, sy'n gwirio cyfesurynnau clic a chyflwr taro'r cylchoedd heb unrhyw neilltuad ychwanegol
- `Captcha(store, salt, config?)`: mae'n rhwymo'r halogen gosod `salt`, y gosodiad dewisol `Config` a'r cefndir storio, ac yn gwirio'r paramedrau
- `Captcha::create_with_seed(seed)`: cynhyrchu `Challenge` yn anghyfartal ac ysgrifennu i'r `store` drwy `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: sbarduno galwad `del(seed)` atomig i'w fwyta a gwirio cyfesurynnau clic
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: dychwelyb pob `Target` (canol a radiws taro) yn ôl algorithm dylunio pendant, a phenderfynu a yw'r cyfesuryn yn taro
- `generate_round(cfg, salt, seed, round_idx)`: tynnu delwedd `Round` unigol a'r awgrymiadau SVG yn annibynnol

### Cysonion a gwallau

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: cyfyngiadau ar halogen, seed, amlder byw rhagosgol, nifer fwyaf seedau storio rhagosgol a nifer fwyaf rowndiau
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, sy'n darparu'r dull `message()`

## Dyluniad pensaernïol

- Deilliad cryptograffig pendant: defnyddiwch `hash_uint64_block` o [blake3](https://github.com/anydb-run/api/tree/main/blake3) i ddeillio seed heb neilltuad mewn cofrestri scalar, a chyfuno â `WyRand` i sicrhau cysondeb cyfesurynnau taro ar draws cefndiroedd
- Cefndir golau nefol a phrosesu gronynnau mewn grwpiau: mae dosbarthiad gronynnau yn defnyddio araeoedd strwythur i ragcyfrifo cydrannau cyfnod cosin a sin; mae'r cefndir Native yn cyflymu darlunio golau nefol a gwrthdaro spotiau heb ganghennau ar ARM64 NEON a x86_64 AVX2 drwy ymestyniadau C/SIMD, tra bod y cefndiroedd eraill yn rhedeg llwybrau scalar neu SWAR ac yn dileu'r meysydd anweledig yn ôl y blwch amgylchynol

## Asesiad perfformiad

${ ./bench.md }

Gweler [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) am y rhaglen feincnod a'r gosodiad dadansoddi amser.
