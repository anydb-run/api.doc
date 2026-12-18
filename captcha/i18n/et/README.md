# captcha

Voolavate osakeste klõpsukontrollkoodi genereerimise ja kontrollimise teek, mis toetab samal ajal Native, Wasm, Wasm-GC ja JS sihtmärke.

Väljakutsepilt renderdatakse dünaamiliseks WebP-animatsiooniks, kasutades sisemiselt [webp](https://github.com/anydb-run/api/tree/main/webp) kahaneva kvaliteediga animatsioonikodeerimiseks ning [blake3](https://github.com/anydb-run/api/tree/main/blake3) deterministlikku võtmejuurutamist ja WyRand-i pseudajuhuslikku voogu, et tagada olekuvabade tabamisalade ja Rusti rakenduse koordinaatide järjepidevus.

## Kasutusnäide

Tuoge sisse `moon.pkg`-is:

```moonbit
import {
  "anydb/api/captcha",
}
```

Genereerige kontrollkood, renderdage interaktiivsed vihjed ning salvestage ja kontrollige kasutaja klõpsu asünkroonselt püsivalt:

```moonbit
// I/O-vaba puhta funktsiooni viis (sobib olukordades, kus võõrustaja juhib ise asünkroonset salvestamist)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Võõrustaja kirjutab asünkroonselt salvestusse ja kustutab kontrollimisel seemne aatomiliselt, seejärel kontrollitakse klõpsu koordinaate
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asünkroonse Store'i viis (toetab korutiinide peatamist ja ühendamist tagapõhja salvestusega)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Genereerige väljakutse ja kirjutage see asünkroonselt store'i (ttl_s~ sekundilise aegumistähtajaga)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips sisaldab järjestatud SVG-vihjegraafikat, ch.rounds[0].webp aga dünaamilist WebP-baitivoolu

// Kontrollimisel käivitatakse seemne aatomiline del(seed)-tarbimine ja pärast valideerimist tühistatakse seemne kehtivus
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Kasutage eraldiseisvaid funktsioone tabamisalade tuletamiseks või ühe vooru väljakutse genereerimiseks:

```moonbit
// Tuletage ainult kontrollipunktid, ilma pildi renderdamiseta
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderdage eraldi kindla vooru interaktiivne graafika ja dünaamiline WebP
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Liidese kirjeldus

### Asünkroonse salvestuse leping

- `Store`: korutiinipõhine asünkroonne ühekordse väljakutse oleku salvestuse liides, mis sisaldab `async fn put(Self, Bytes, ttl_s~ : Int32)`-i (seemne ja sekundilise aegumistähtaja kirjutamine) ning `async fn del(Self, Bytes) -> Bool`-i (seemne aatomiline kustutamine ja selle kehtivuse tagastamine)
- `MemStore(max_entries?, now_ms?)`: mällu kaardistatud `Store`-i referentsrakendus, mis toetab maksimaalset kirjade arvu ja kohandatavat kellaajakutset

### Genereerimise ja kontrollimise sisenemispunktid

- `Config` / `Config::default()`: seadistab lõuendi laiuse ja kõrguse, kodeerimiskvaliteeti, aegumistähtaja, voorude arvu ja tabamustolerantsi
- `create_challenge(cfg, salt, seed)`: I/O-vaba puhas
- `verify_clicks(cfg, salt, seed, clicks)`: I/O-vaba puhasfunktsioon, mis ilma täiendava mäluvaru eraldamata valideerib klõpsukoordinaate ja ringiala tabamisseisundit
- `Captcha(store, salt, config?)`: seob luuresoola `salt`, valikulise konfiguratsiooni `Config` ja salvestustaguse ning valideerib parameetreid
- `Captcha::create_with_seed(seed)`: genereerib asünkroonselt `Challenge` ja kirjutab selle `store`-i läbi `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: käivitab atomilise `del(seed)`-i, mis tarbib kutse, ning valideerib klõpsukoordinaate
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: tagastab deterministliku paigutusalgoritmi alusel kõik `Target`-id (keskpunkt ja tabamusraadius) ning määrab, kas koordinaat tabab
- `generate_round(cfg, salt, seed, round_idx)`: renderdab iseseisvalt ühe vooru `Round` pildi ja SVG-vihje

### Konstandid ja vead

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: soola pikkus, seemne pikkus, vaikimisi kehtivusaeg, vaikimisi maksimaalne salvestatavate seemnete arv ja maksimaalse voorude arvu piirang
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, pakub meetodit `message()`

## Arhitektuurilahendus

- Deterministlik krüptograafiline tuletamine: kasutatakse [blake3](https://github.com/anydb-run/api/tree/main/blake3) funktsiooni `hash_uint64_block`, et skalaarregistrites ilma mäluvaru eraldamata tuletada seemeid; koos `WyRand`-iga tagatakse tabamiskoordinaatide järjepidevus erinevate taguste vahel
- Taustavalguse taust ja osakeste partitöötlus: osakeste jaotuse jaoks eelarvutatakse struktuurimassiivis sinusoidse ja kosinuse faasikomponendid; Native-tagune kiirendab C/SIMD-laiendustega ARM64 NEON-i ja x86_64 AVX2 taustavalguse joonistamist ning harutahtmatute valguslaikude liitmist, ülejäänud tagused kasutavad skalaar- või SWAR-teid ning välistavad ümbriskasti alusel nähtamatud alad

## Tootluse hindamine

${ ./bench.md }

Baasprotseduuride ja täitmiseaja profiilerimise konfiguratsioonid asuvad aadressil [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
