# captcha

Llibreria de generació i validació de captchas per clic amb partícules de llum, amb suport simultani per a les plataformes Native, Wasm, Wasm-GC i JS com a objectius.

La imatge del repte es renderitza com a animació WebP dinàmica; internament depèn de [webp](https://github.com/anydb-run/api/tree/main/webp) per a la codificació amb pèrdua d'animacions i utilitza la derivació determinista de claus mitjançant [blake3](https://github.com/anydb-run/api/tree/main/blake3) juntament amb el flux pseudoaleatori WyRand per garantir que les zones d'encert sense estat siguin coordenada a coordenada idèntiques a les de la implementació en Rust.

## Exemples d'ús

Importar a `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generar el captcha, renderitzar les indicacions interactives i persistir i validar de forma asincròna les clics de l'usuari:

```moonbit
// Mètode de funció pura sense I/O (adeguat per a escenaris on l'amfitrió controla l'emmagatzematge asincró per si mateix)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// L'amfitrió escriu asincrònicament a l'emmagatzematge i suprimeix la llavor de forma atòmica en validar, a continuació comprova les coordenades de clic
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Mètode d'emmagatzemat
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Genera un repte i l'escriu de manera asíncrona al store (amb un temps d'expiració de nivell de segons ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips conté gràfics d'indicació SVG ordenats, i ch.rounds[0].webp és un flux de bytes WebP dinàmic

// Durant la validació, s'activa el consum atòmic de del(seed) i, un cop verificat, es revoca la llavor
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Utilitza una funció independent per deduir la zona d'encert o per generar un repte d'una única ronda:

```moonbit
// Només dedueix els punts de validació; no executa el renderitzat d'imatge
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderitza de manera independent els gràfics interactius i el WebP dinàmic de la ronda especificada
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Descripció de la interfície

### Contracte d'emmagatzematge asíncron

- `Store`: trait d'emmagatzematge d'estat de repte d'ús únic, asíncron per coroutines; inclou `async fn put(Self, Bytes, ttl_s~ : Int32)` (escriu la llavor i el temps d'expiració en segons) i `async fn del(Self, Bytes) -> Bool` (suprimeix de manera atòmica i retorna si la llavor era vàlida)
- `MemStore(max_entries?, now_ms?)`: implementació de referència del `Store` basat en mapa de memòria, compatible amb un límit màxim d'entrades i una crida de retorn personalitzable del rellotge

### Punts d'entrada per a la generació i la validació

- `Config` / `Config::default()`: configura l'amplada i l'alçada del llenç, la qualitat de codificació, el temps d'expiració, el nombre de rondes i la tolerància d'encert
- `create_challenge(cfg, salt, seed)`: funció pura sense E/S que genera un `Challenge` que inclou totes les rondes
- `verify_clicks(cfg, salt, seed, clicks)`: funció pura sense E/S que valida les coordenades dels clics i l'estat d'encert dins dels cercles sense cap allocació addicional
- `Captcha(store, salt, config?)`: vincula la sal de desplegament `salt`, una configuració opcional `Config` i el backend d'emmagatzematge, i valida els paràmetres
- `Captcha::create_with_seed(seed)`: genera de manera asíncrona un `Challenge` i l'escriu al `store` mitjançant `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: activa la crida de consum atòmic de `del(seed)` i valida les coordenades dels clics
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: retorna tots els `Target` (centre i radi d'encert) segons un algorisme de disposició determinista i determina si les coordenades encerten
- `generate_round(cfg, salt, seed, round_idx)`: renderitza de manera independent la imatge de la ronda `Round` i les indicacions SVG

### Constants i errors

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: restriccions per a la sal, la llavor, el temps de validesa per defecte, el nombre màxim de llavors en memòria cau per defecte i el nombre màxim de rondes
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; ofereix el mètode `message()`

## Disseny arquitectònic

- Derivació criptogràfica determinista: utilitza `hash_uint64_block` de [blake3](https://github.com/anydb-run/api/tree/main/blake3) per derivar llavors sense allocació dins de registres escalars, i combina `WyRand` per garantir la coherència de les coordenades d'encert entre backends
- Fons de llum natural i processament per lots de partícules: la distribució de partícules precalcula les components de fase del sinus i el cosinus mitjançant una estructura d'arrays; el backend Natiu accelera mitjançant extensions C/SIMD el dibuix de la llum natural i l'antialiàsing sense bifurcacions de les taques de llum per a ARM64 NEON i x86_64 AVX2, mentre que els altres backends executen les vies escalar o SWAR i descarten les zones no visibles segons les caixes envolupants

## Avaluació del rendiment

${ ./bench.md }

La configuració del programa de referència i l'anàlisi dels temps d'execució es troba a [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
