# captcha

Fényfolyam-részecske kattintásos CAPTCHA-generáló- és -ellenőrzőkönyvtár natív, Wasm, Wasm-GC és JS célokat egyaránt támogat.

A kihívási képet dinamikus WebP-animációként jelenítik meg; belsőleg a [webp](https://github.com/anydb-run/api/tree/main/webp) biztosítja a veszteséges animációkódolást, a [blake3](https://github.com/anydb-run/api/tree/main/blake3) determinisztikus kulcsszármaztatás és a WyRand pszeudovéletlen szám-áram pedig garantálja, hogy az állapotmentes találati tartományok a Rust-implementációval koordináta-szintű pontossággal egyezzenek.

## Használati példa

Importálás a `moon.pkg` fájlba:

```moonbit
import {
  "anydb/api/captcha",
}
```

CAPTCHA generálása, interaktív útmutatók megjelenítése, valamint a felhasználói kattintások aszinkronos tárolása és ellenőrzése:

```moonbit
// I/O nélküli tiszta függvényes mód (akkor használható, ha a gazda alkalmazás saját maga kezeli az aszinkron tárolást)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// A gazda aszinkronosan ír a tárolóba, az ellenőrzéskor atomikusan törli a seedet, majd leellenőrzi a kattintási koordinátákat
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Aszinkron Store mód (coroutine-felfüggesztést biztosít a backend tárolóhoz való csatlakozáshoz)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Kihívás generálása és aszinkron írás a store-ba (ttl_s~ másodperces lejárati idővel)
let ch = cap.create_with_seed(seed)
// A ch.rounds[0].tips a rendezett SVG-útmutató grafika, a ch.rounds[0].webp pedig a dinamikus WebP-bájtfolyam

// Az ellenőrzéskor atomikus del(seed) fogyasztás indul el; az érvényesítés után a seedet visszavonják
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

A találati tartomány független függvénnyel történő meghatározása vagy egyetlen kör kihívásának generálása:

```moonbit
// Csak az ellenőrzési pontok meghatározása, képmegjelenítés nélkül
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Az adott kör interaktív grafikájának és dinamikus WebP-tartalmának független megjelenítése
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Felületi leírás

### Aszinkron tárolási szerződés

- `Store`: coroutine-alapú, egyszeri kihívás-állapot aszinkron tárolásának interfésze, amely tartalmazza az `async fn put(Self, Bytes, ttl_s~ : Int32)` függvényt (a seed és a másodperces lejárati idő beírása), valamint az `async fn del(Self, Bytes) -> Bool` függvényt (atomikus törlés, a seed érvényességét visszaadva)
- `MemStore(max_entries?, now_ms?)`: a memórialeképezett `Store` referenciaimplementáció, amely támogatja a maximális bejegyzésszám felső korlátját és a testreszabható óra-visszahívást

### Generálás és ellenőrzés belépési pontjai

- `Config` / `Config::default()`: a vászon szélességének és magasságának, a kódolási minőségnek, a lejárati időnek, a körök számának és a találati tűréshatárnak a beállítása
- `create_challenge(cfg, salt, seed)`: I/O nélküli tiszta függvény, amely az összes kört tartalmazó `Challenge`-t hoz létre
- `verify_clicks(cfg, salt, seed, clicks)`: I/O nélküli tiszta függvény, amely további memóriakiosztás nélkül ellenőrzi a kattintási koordinátákat és a kör-alapú találati állapotot
- `Captcha(store, salt, config?)`: a telepítési `salt` értéket, az opcionális `Config` konfigurációt és a tároló-backend-t köti össze, paramétereket ellenőrizve
- `Captcha::create_with_seed(seed)`: aszinkronan generál `Challenge`-t, majd a `put(seed, ttl_s~)` segítségével elmenti a `store`-ba
- `Captcha::verify(seed, clicks)`: atomikus `del(seed)` fogyasztást indít, majd a kattintási koordinátákat ellenőrzi
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: a determinisztikus elrendezési algoritmus alapján visszaadja az összes `Target`-et (központ és találati sugár), valamint meghatározza, hogy a koordináta találati tartományba esik-e
- `generate_round(cfg, salt, seed, round_idx)`: egyetlen `Round` képét és SVG-útmutatóját függetlenül jeleníti meg

### Konstansok és hibák

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: a só hosszának, a seed hosszának, az alapértelmezett érvényességi időnek, az alapértelmezett maximális gyorsítótárazott seedszámnak és a maximális körök számának korlátai
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; `message()` metódust biztosít

## Architektúra

- Determinisztikus kriptográfiai származtatás: a [blake3](https://github.com/anydb-run/api/tree/main/blake3) `hash_uint64_block` függvénye segítségével skalárregiszterben, memóriakiosztás nélkül származtatja a seedeket; a `WyRand` biztosítja a találati koordináták konzisztenciáját a különböző backendeken
- Égbolti háttér és részecske-csomagfeldolgozás: a részecskék eloszlásához struktúra-tömbökben előre kiszámolt szinusz- és koszinusz-fázis-komponenseket használnak. A natív backend C/SIMD-bővítményekkel gyorsítja az ARM64 NEON és x86_64 AVX2 égbolti rajzolását és az ágazatlan fénypont-keverést; a többi backend skaláris vagy SWAR-menetet futtat, és a borítódoboz alapján kiszűri a nem látható tartományokat

## Teljesítményértékelés

${ ./bench.md }

A benchmarkprogram és az időzítési elemzés konfigurációja a [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) könyvtárban található.
