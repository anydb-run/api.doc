# captcha

Knjižnica za ustvarjanje in preverjanje CAPTCHA-jev s svetlobnimi delci in klikanjem, ki podpira tarče Native, Wasm, Wasm-GC in JS.

Izazivna slika se prikaže kot dinamična animacija WebP, notranje pa je odvisna od [webp](https://github.com/anydb-run/api/tree/main/webp) za kodiranje animacij z izgubo ter prek [blake3](https://github.com/anydb-run/api/tree/main/blake3) zagotavlja deterministično izpeljavo ključev in pretok psevdona slučajnih vrednosti WyRand, da se območja zadetkov brez stanja ujema z vsako koordinato v implementaciji v Rustu.

## Primer uporabe

V `moon.pkg` uvozite:

```moonbit
import {
  "anydb/api/captcha",
}
```

Ustvarite CAPTCHA, prikažite interaktivne namige ter asinhrono trajno shranite in preverite uporabnikove klike:

```moonbit
// Čista funkcija brez I/O (primerna, kadar gostitelj sam nadzoruje asinhrono shranjevanje)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Gostitelj asinhrono shrani podatke, ob preverjanju atomsko izbriše seed in nato preveri koordinate klikov
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Način z asinhronim Store (podpira prekinitve korutin za povezavo s hraniščem v ozadju)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Ustvari izziv in ga asinhrono shrani v store (s časom izteka ttl_s~ v sekundah)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips vsebuje urejene SVG-likovne namige, ch.rounds[0].webp pa dinamični pretok bajtov WebP

// Ob preverjanju se sproži atomsko klicanje del(seed) za porabo, po preveritvi pa se seed razveljavi
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Z neodvisnimi funkcijami izpeljite območja zadetkov ali ustvarite en krog izziva:

```moonbit
// Samo izpeljite preverjalne točke, ne prikažite slike
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Samostojno prikažite interaktivne like in dinamični WebP za določeni krog
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Opis vmesnikov

### Pogodba o asinhronem shranjevanju

- `Store`: značilnost shranjevanja stanja enkratnega izziva z asinhronimi korutinami, ki vključuje `async fn put(Self, Bytes, ttl_s~ : Int32)` (shranjevanje seeda in časa izteka v sekundah) ter `async fn del(Self, Bytes) -> Bool` (atomsko brisanje in vračilo, ali je bil seed veljaven)
- `MemStore(max_entries?, now_ms?)`: referenčna implementacija `Store` z preslikavo pomnilnika, ki podpira največje število vnosov in prilagodljiv klicni mehanizem ure

### Vstopne točke za ustvarjanje in preverjanje

- `Config` / `Config::default()`: konfigurira širino in višino platna, kakovost kodiranja, čas izteka, število krogov in toleranco zadetkov
- `create_challenge(cfg, salt, seed)`: čista funkcija brez I/O, ki ustvari `Challenge` z vsemi krogi
- `verify_clicks(cfg, salt, seed, clicks)`: čista funkcija brez I/O, ki brez dodatne alokacije preveri koordinate klikov in stanje zadetkov v krožnih območjih
- `Captcha(store, salt, config?)`: poveže implementacijski sol `salt`, neobvezno konfiguracijo `Config` in hranišče v ozadju ter preveri parametre
- `Captcha::create_with_seed(seed)`: asinhrono ustvari `Challenge` in ga prek `put(seed, ttl_s~)` shrani v `store`
- `Captcha::verify(seed, clicks)`: sproži atomsko klicanje `del(seed)` za porabo in preveri koordinate klikov
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: po determinističnem algoritmu postavitve vrne vse `Target` (središča in polmere zadetkov) ter preveri, ali koordinata zadene
- `generate_round(cfg, salt, seed, round_idx)`: samostojno prikaže sliko in SVG-namig za posamezen krog `Round`

### Konstante in napake

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: omejitve za dolžino sola, seeda, privzeti čas veljavnosti, privzeto največje število predpomnjenih seedov in največje število krogov
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; zagotavlja metodo `message()`

## Arhitekturna zasnova

- Deterministična kriptografska izpeljava: z `hash_uint64_block` iz [blake3](https://github.com/anydb-run/api/tree/main/blake3) v skalarne registre brez alokacije izpeljemo seed, s kombinacijo z `WyRand` pa zagotovimo ujemanje koordinat zadetkov med različnimi zalednimi implementacijami
- Ozadje z nebesno svetlobo in obdelava paketov delcev: porazdelitev delcev uporablja vnaprej izračunane komponente sinusov in kosinusov faz v polju struktur. Zaledna implementacija Native prek razširitev C/SIMD pospešuje risanje nebesne svetlobe in mešanje svetlobnih madežev brez vejic z ARM64 NEON in x86_64 AVX2, preostale zaledne implementacije pa izvajajo skalarne poti ali SWAR ter po okvirih ovijanja izločajo nevidna območja

## Merjenje zmogljivosti

${ ./bench.md }

Konfiguracijo referenčnega programa in analize časa izvajanja najdete v [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
