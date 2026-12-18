# captcha

O bibliotecă pentru generarea și verificarea codurilor de verificare prin selecție cu particule luminoase, care suportă simultan țintele Native, Wasm, Wasm-GC și JS.

Imaginea de provocare este randată ca o animație WebP dinamică; intern se bazează pe [webp](https://github.com/anydb-run/api/tree/main/webp) pentru codificarea animației cu pierderi, iar prin derivarea deterministă a cheilor cu [blake3](https://github.com/anydb-run/api/tree/main/blake3) și fluxul pseudorandom WyRand, zonele de lovire fără stare sunt garantate a fi identice coordonată cu coordonată cu implementarea Rust.

## Exemplu de utilizare

Introduceți în `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generați codul de verificare, randați indiciile interactive, persistați asincron și verificați clicurile utilizatorului:

```moonbit
// Mod de funcție pură fără I/O (potrivit pentru scenarii în care gazda controlează în mod autonom stocarea asincronă)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Gazda scrie asincron în stocare, șterge atomic seed-ul la verificare, apoi verifică coordonatele clicului
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Mod de Store asincron (suportă suspendarea corutinelor pentru conectarea la stocarea backend)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generează provocarea și o scrie asincron în store (cu timp de expirare la nivel de secunde ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips este grafica de indiciu SVG ordonată, iar ch.rounds[0].webp este fluxul de biți WebP dinamic

// La verificare se declanșează consumul atomic del(seed); după validare, seed-ul este revocat
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Folosiți funcții independente pentru a deduce zonele de lovire sau pentru a genera o singură rundă de provocare:

```moonbit
// Deduce doar punctele de verificare, fără a randa imaginea
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Randare independentă a graficii interactive și a WebP-ului dinamic pentru o rundă specificată
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Descrierea interfețelor

### Contractul de stocare asincronă

- `Store`: caracteristica stocării stării provocării, o singură dată, în mod asincron prin corutine; include `async fn put(Self, Bytes, ttl_s~ : Int32)` (scrie seed-ul și timpul de expirare în secunde) și `async fn del(Self, Bytes) -> Bool` (șterge atomic și returnează dacă seed-ul era valid)
- `MemStore(max_entries?, now_ms?)`: implementare de referință a unui `Store` mapat în memorie, care suportă o limită maximă de intrări și un callback personalizat pentru ceas

### Puncte de intrare pentru generare și verificare

- `Config` / `Config::default()`: configurează lățimea și înălțimea pânzei, calitatea codificării, timpul de expirare, numărul de runde și toleranța de lovire
- `create_challenge(cfg, salt, seed)`: funcție pură fără I/O, care generează un `Challenge` ce conține toate rundele
- `verify_clicks(cfg, salt, seed, clicks)`: funcție pură fără I/O, care verifică coordonatele clicurilor și starea de lovire a domeniilor circulare, fără alocări suplimentare
- `Captcha(store, salt, config?)`: leagă valoarea de salt de implementare `salt`, o configurație opțională `Config` și un backend de stocare, apoi validează parametrii
- `Captcha::create_with_seed(seed)`: generează asincron un `Challenge` și îl scrie în `store` prin `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: declanșează apelul de consum atomic `del(seed)` și verifică coordonatele clicurilor
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: returnează toți `Target`-ii (centrul și raza de lovire) conform unui algoritm de aranjare determinist și stabilește dacă o coordonată lovește ținta
- `generate_round(cfg, salt, seed, round_idx)`: randează independent imaginea și indiciile SVG pentru o singură rundă `Round`

### Constante și erori

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: constrângeri pentru lungimea saltului, lungimea seed-ului, durata de viață implicită, numărul maxim implicit de seed-uri în cache și numărul maxim de runde
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, oferind metoda `message()`

## Proiectarea arhitecturii

- Derivare criptografică deterministă: se folosește `hash_uint64_block` din [blake3](https://github.com/anydb-run/api/tree/main/blake3) pentru a deriva seed-uri fără alocări în registre scalare, combinat cu `WyRand` pentru a garanta coerența coordonatelor de lovire între backend-uri
- Fond de lumină cerescă și procesare în lot a particulelor: distribuția particulelor precalculează componentele de fază sinusoidală și cosinusoidală într-un tablou de structuri; backend-ul Native accelerează prin extensii C/SIMD desenarea luminii ceresci și suprapunerea fără ramificații a petelor luminoase pe ARM64 NEON și x86_64 AVX2, în timp ce celelalte backend-uri rulează pe căi scalare sau SWAR și elimină zonele invizibile conform cutiilor de învelire

## Evaluarea performanței

${ ./bench.md }

Configurațiile programului de benchmark și ale profilării duratelor se găsesc în [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
