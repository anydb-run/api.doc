# captcha

Argi-partikulen bidezko klik-egiaztagiriak sortzeko eta egiaztatzeko liburutegia; Native, Wasm, Wasm-GC eta JS helburuak babesten ditu.

Erronka-irudia WebP animazio dinamiko gisa errendatzen da; barnean [webp](https://github.com/anydb-run/api/tree/main/webp) erabiltzen du galeradun animazio-kodetzea egiteko, eta [blake3](https://github.com/anydb-run/api/tree/main/blake3) bidezko giltza-deribazio determinista eta WyRand ausazko-fluxu faltsuaren bidez bermatzen du egoerarik gabeko ohartu-eremuak Rusteko inplementazioarekin koordenatuka koordenatu egon daitekeela.

## Erabilera-adibideak

`moon.pkg` fitxategian sartu:

```moonbit
import {
  "anydb/api/captcha",
}
```

Sortu egiaztagiria, errendatu interakzio-iradokizunak, gorde asinkronoki eta egiaztatu erabiltzailearen klikak:

```moonbit
// I/O-rik gabeko funtzio garbia (hostak berez kontrolatu biltegiratze asinkronoa nahi duen eszenatokiak egokia)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Hostak asinkronoki idazten du biltegira, seed-a atomikoki ezabatzen du egiaztapenean, eta gero klik-koordenatuak konparatzen ditu
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Store asinkronoa (korutinen eteten eta atzeko biltegiratzearekin konektatzeko aukera)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Sortu erronka eta idatzi asinkronoki store-ra (ttl_s~ segundoko iraungitze-denborarekin)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips SVG iradokizun-grafiko ordenatua da; ch.rounds[0].webp WebP dinamikoko byte-fluxua

// Egiaztapenean del(seed) kontsumo atomikoa aktibatzen da; egiaztatu ondoren seed-a baliogabetzen da
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Erabili funtzio independenteak ohartu-eremua kalkulatzeko edo bira-bat erronka sortzeko:

```moonbit
// Egiaztapen-puntuak bakarrik kalkulatzen ditu; irudi-errendatzerik egin ez
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Bira jakin baten interakzio-grafikoak eta WebP dinamikoa modu independentean errendatu
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Interfazeen deskribapena

### Biltegiratze asinkronoaren kontratua

- `Store`: korutinen bidezko erronka-egoeraren behin-behineko biltegiratzearen ezaugarria; `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed-a eta segundoko iraungitze-denbora idazteko) eta `async fn del(Self, Bytes) -> Bool` (seed-a atomikoki ezabatu eta baliozkotasuna itzultzeko) metodoak ditu
- `MemStore(max_entries?, now_ms?)`: memoria-mapatutako `Store`-ren erreferentzia-inplementazioa; gehieneko elementu-kopurua eta erloju-deitu pertsonalizatua onartzen ditu

### Sorkuntza- eta egiaztapen-sarrerak

- `Config` / `Config::default()`: koadroaren zabalera eta altuera, kodetze-kalitatea, iraungitze-denbora, birren kopurua eta ohartze-tolerantzia konfiguratzeko
- `create_challenge(cfg, salt, seed)`: I/O-rik gabeko funtzio garbia; bir guztiak barne hartzen dituen `Challenge` bat sortzen du
- `verify_clicks(cfg, salt, seed, clicks)`: I/O-rik gabeko funtzio garbia; gehigarriko esleipenik gabe egiaztatzen ditu klik-koordenatuak eta zirkulu-eremuen ohartu-egoera
- `Captcha(store, salt, config?)`: salt-aren balioa, aukerako `Config` konfigurazioa eta biltegiratze-atzealdea lotzen ditu, eta parametroak egiaztatzen ditu
- `Captcha::create_with_seed(seed)`: asinkronoki sortzen du `Challenge` bat eta `put(seed, ttl_s~)` bidez idazten du `store`-an
- `Captcha::verify(seed, clicks)`: `del(seed)` kontsumo atomikoa aktibatzen du eta klik-koordenatuak egiaztatzen ditu
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: diseinu deterministaren algoritmoaren arabera `Target` guztiak itzultzen ditu (zentroa eta ohartze-erradioa), eta koordenatuak eremuan ote dauden egiaztatzen du
- `generate_round(cfg, salt, seed, round_idx)`: bira bakar bateko `Round` irudia eta SVG iradokizuna modu independentean errendatzen ditu

### Konstanteak eta akatsak

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: gatzaren eta seedaren luzerak, lehenetsitako iraungitze-denbora, lehenetsitako seed gorde daitezkeen gehieneko kopurua eta gehieneko birren kopurua
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; `message()` metodoa eskaintzen du

## Arkitektura-diseinua

- Deribazio kriptografiko determinista: [blake3](https://github.com/anydb-run/api/tree/main/blake3) liburutegiko `hash_uint64_block` erabiltzen da seed-a erregistro eskalarretan esleipenik gabe deribatzeko; `WyRand`-rekin batera, atzealdeen artean ohartutako koordenatuak koherenteak izatea bermatzen du
- Argi-zeruaren atzealdea eta partikulen taldekako prozesamendua: partikulen banaketarako, aurretik kalkulatutako sinuso-kosinu fase-konponenteak dituen egitura-array bat erabiltzen da. Native atzealdeak C/SIMD hedapenak erabiltzen ditu ARM64 NEON eta x86_64 AVX2 bidez argi-zeruaren marrazketa eta adarrik gabeko argi-puntuen superposizioa azkartzeko; gainerako atzealdeek bide eskalarrak edo SWAR baliatzen dituzte, eta inguratze-kutxaren bidez ikusezin dagoen eremua baztertzen dute

## Errendimendu-ebaluazioa

${ ./bench.md }

Neurketa-erreferentziako programaren eta denbora-analisiaren konfigurazioa [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) direktorioan dago.
