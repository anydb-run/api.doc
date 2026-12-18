# captcha

Knjižnica za generiranje i provjeru CAPTCHA-e s dinamičnim česticama, koja podržava ciljne platforme Native, Wasm, Wasm-GC i JS.

Izazovna slika renderira se kao dinamička WebP animacija, pri čemu se kodiranje animacije s gubicima internu provodi pomoću [webp](https://github.com/anydb-run/api/tree/main/webp), a determinističko izvođenje ključa putem [blake3](https://github.com/anydb-run/api/tree/main/blake3) i pseudoslučajni tok WyRand jamče da su područja pogodaka bez stanja i rezultati Rust implementacije identični po koordinatama.

## Primjer upotrebe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generirati CAPTCHA, renderirati interaktivne upute i asinkrono trajno spremiti podatke te provjeriti korisnikove klikove:

```moonbit
// Način bez I/O-a, kao čista funkcija (prikladan kada domaćin sam upravlja asinkronim spremanjem)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Domaćin asinkrono zapisuje u spremište, pri provjeri atomski briše seed, a zatim provjerava koordinate klikova
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Način s asinkronim Storeom (podržava pauziranje korutina radi povezivanja s backend spremištem)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generirati izazov i asinkrono ga zapisati u store (s rokom trajanja od ttl_s~ sekundi)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips sadržava uređene SVG grafikone s uputama, a ch.rounds[0].webp dinamički WebP bajtovni tok

// Provjera pokreće atomsko brisanje del(seed), a nakon potvrde poništava seed
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Samostalno izvesti područje pogotka ili generirati jedan krug izazova:

```moonbit
// Izvesti samo koordinate za provjeru, bez renderiranja slike
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Samostalno renderirati interaktivne grafikone i dinamički WebP za zadani krug
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Opis sučelja

### Ugovor o asinkronom spremanju

- `Store`: obilježje asinkronog spremanja stanja izazova u korutinama, koje uključuje `async fn put(Self, Bytes, ttl_s~ : Int32)` (zapisivanje seeda i roka trajanja u sekundama) i `async fn del(Self, Bytes) -> Bool` (atomsko brisanje s povratkom informacije o tome je li seed bio valjan)
- `MemStore(max_entries?, now_ms?)`: referentna implementacija `Storea` preslikana u memoriju, koja podržava maksimalan broj stavki i prilagodljiv poziv za trenutno vrijeme

### Ulazne točke za generiranje i provjeru

- `Config` / `Config::default()`: konfigurira širinu i visinu platna, kvalitetu kodiranja, rok trajanja, broj krugova i toleranciju pogotka
- `create_challenge(cfg, salt, seed)`: čista funkcija bez I/O-a koja generira `Challenge` sa svim krugovima
- `verify_clicks(cfg, salt, seed, clicks)`: čista funkcija bez I/O-a koja bez dodatne alokacije provjerava koordinate klikova i status pogodaka u kružnim područjima
- `Captcha(store, salt, config?)`: povezuje salt za implementaciju `salt`, opcionalnu konfiguraciju `Config` i backend spremišta te provjerava parametre
- `Captcha::create_with_seed(seed)`: asinkrono generira `Challenge` i zapisuje ga u `store` putem `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: pokreće atomsko brisanje `del(seed)` i provjerava koordinate klikova
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: prema determinističkom algoritmu rasporeda vraća sve `Target` (središta i radijusi pogotka) te određuje je li koordinata pogodila cilj
- `generate_round(cfg, salt, seed, round_idx)`: samostalno renderira sliku i SVG upute za jedan krug `Round`

### Konstante i pogreške

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: ograničenja za salt, seed, zadani rok trajanja, maksimalan broj pohranjenih seedova i broj krugova
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, uz metodu `message()`

## Arhitektonski dizajn

- Determinističko kriptografsko izvođenje: pomoću `hash_uint64_block` iz [blake3](https://github.com/anydb-run/api/tree/main/blake3) izvodimo seed u skalarnim registrima bez alokacije, a u kombinaciji s `WyRand` jamčimo dosljednost koordinata pogodaka između backenda
- Pozadina s difuznim svjetlom i grupna obrada čestica: raspodjela čestica unaprijed izračunava komponente faznog pomaka sinusoida pomoću niza struktura; Native backend putem C/SIMD proširenja ubrzava crtanje difuznog svjetla i bezgrananu miješanje svjetlosnih mrlja na ARM64 NEON i x86_64 AVX2, dok ostali backendi izvode skalarnu ili SWAR rutinu te prema okviru omeđivanja odbacuju nevidljiva područja

## Procjena performansi

${ ./bench.md }

Konfiguracija referentnih testova i analize vremena izvršavanja dostupna je u [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
