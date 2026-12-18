# captcha

Kituo cha kuunda na kuthibitisha captcha ya kupiga chembe za miale ya mwanga, kinakumbatia Native, Wasm, Wasm-GC na JS kwa pamoja.

Picha ya changamoto inarenderwa kama animation ya WebP, inategemea ndani [webp](https://github.com/anydb-run/api/tree/main/webp) kufanya muundo wa animation wenye hasara, na kupitia [blake3](https://github.com/anydb-run/api/tree/main/blake3) kutolea kizunguzi kwa uwiano pamoja na mtiririko wa pseudo-random wa WyRand kuhakikisha maeneo ya kufungwa bila hali yanalingana na uendeshaji wa Rust kwa kifuu kila.

## Mifano ya Matumizi

Ingiza ndani ya `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Tengeneza captcha, rendera ishara za mwingiliano na kudumisha na kuthibitisha mabadiliko ya mtumiaji kwa njia ya async:

```moonbit
// Mbinu ya kazi isiyo na I/O (inayofaa kwa hali ambapo host anayaweka ajiri ya hifadhi ya async)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Host anaandika hifadhi kwa async na kufuta seed kwa atomiki wakati wa kuthibitisha, kisha kuthibitisha kifuu cha kupiga
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Mbinu ya Store ya async (inayoweza kusimamisha coroutine kwa kuunganisha hifadhi ya nyuma)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Tengeneza changamoto na kuandika kwenye store kwa async (ikiwa na wakati wa kuziba kwa sekunde ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips ni mchoro wa ishara za SVG zilizopangwa, ch.rounds[0].webp ni mtiririko wa baiti za WebP ya animation

// Wakati wa kuthibitisha, utaka del(seed) kwa atomiki, baada ya uthibitisho kufuta seed
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Tumia kazi huria kutambua maeneo ya kufungwa au kutengeneza changamoto ya mzunguko mmoja:

```moonbit
// Tutambua kwa tu maeneo ya kuthibitisha, haiwezi ku-rendera picha
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Rendera kwa kazi huria mchoro wa mwingiliano na WebP ya animation kwa mzunguko uliokamata
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Maelezo ya Mwingiliano

### Mkataba wa Hifadhi ya Async

- `Store`: sifa ya hifadhi ya hali ya changamoto ya mara moja kwa coroutine ya async, ikiwa na `async fn put(Self, Bytes, ttl_s~ : Int32)` (kuandika seed na wakati wa kuziba kwa sekunde) na `async fn del(Self, Bytes) -> Bool` (kufuta kwa atomiki na kurudisha kama seed inaweza kutumika)
- `MemStore(max_entries?, now_ms?)`: uendeshaji wa kielelezo wa `Store` wa ram, unakumbatia mpaka wa vinyumbusho vya juu na kumbukumbu ya saa ya kipekee

### Ingilio la Kutengeneza na Kuthibitisha

- `Config` / `Config::default()`: kuweka urefu na mpana wa canvas, ubora wa muundo, wakati wa kuziba, idadi ya mizunguko na ukubali wa kufungwa
- `create_challenge(cfg, salt, seed)`: kazi isiyo na I/O, inayotengeneza `Challenge` iliyo na mizunguko yote
- `verify_clicks(cfg, salt, seed, clicks)`: kazi isiyo na I/O, kuthibitisha kifuu cha kupiga na hali ya kufungwa kwa eneo la duara bila mpango wa ziada
- `Captcha(store, salt, config?)`: kuunganisha thamani ya salt ya usafirishaji `salt`, `Config` chaguo na hifadhi ya nyuma na kuthibitisha viambishi
- `Captcha::create_with_seed(seed)`: kutengeneza `Challenge` kwa async na kuandika kwenye `store` kupitia `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: kuita del(seed) kwa atomiki na kuthibitisha kifuu cha kupiga
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: kurejesha `Target` zote (kituo cha duara na radius ya kufungwa) kwa kutumia algoridi ya mpangilio wa uwiano na kutoa uamuzi wa kama kifuu kina kufungwa
- `generate_round(cfg, salt, seed, round_idx)`: ku-rendera kwa kazi huria picha ya `Round` moja na ishara za SVG

### Takatifu na Makosa

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: thamani ya salt, seed, wakati wa kawaida wa kuziba, idadi ya juu ya kawaida ya seed kwenye kumbukumbu na mpaka wa mizunguko ya juu
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, inatoa mbinu ya `message()`

## Ubuni wa Muundo

- Kutolea kizunguzi cha kidokumu cha uwiano: kutumia `hash_uint64_block` ya [blake3](https://github.com/anydb-run/api/tree/main/blake3) kwenye kumbukumbu ya scalar bila mpango wa ziada kutolea seed, ikishikikishiwa na `WyRand` kuwahakikisha kifuu zinazolingana kati ya mabehindi
- Hali ya miale ya mwanga na ushirikiano wa chembe: utaratibu wa chembe unatumia safu ya vifungo kupangia awamu ya sine na cosine, kizingiti cha Native kinapitisha kwa C/SIMD kurahisisha ARM64 NEON na x86_64 AVX2 kucheza miale na kuchanganya miale bila mkondo, mabehindi mengine yanakimbika njia ya scalar au SWAR na kutenga sehemu isiyonekana kwa kutumia kivu cha mfumo

## Ushushaji wa Utendaji

${ ./bench.md }

Mfano wa msingi na ushirikiano wa ushughulikiaji wa wakati utaonekana kwenye [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
