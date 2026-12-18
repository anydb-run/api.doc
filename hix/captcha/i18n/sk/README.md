# hix/captcha

Middleware pre výberové overovacie kódy a balenie linkového protokolu určené pre RPC server `hix`.

Po namontovaní middlewareu pre smerovanie HTTP sa automaticky spracúva odosielanie úloh na `POST /captcha` a pri volaní `extract_captcha` v RPC spracovateľskej funkcii sa zo záťaže rozšírenia hromadných požiadaviek dekodujú súradnosti používateľských kliknutí, volá sa podkladové overenie a v prípade zlyhania alebo chýbajúcej hodnoty sa automaticky odosiela nová úloha a rámec stavu `Captcha`.

Podkladový motor časticových overovacích kódov pozri [captcha](https://github.com/anydb-run/api/tree/main/captcha), bezstavové ukladanie osiov založené na Valkey/Redis pozri [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Príklad použitia

Importujte v `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Namontujte middleware overovacieho kódu a extrahujte overenie na chránených RPC koncových bodoch:

```moonbit
// Inicializujte podkladovú inštanciu overovacieho kódu a namontujte middleware (predvolene počúva POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// V RPC rozhraniach vyžadujúcich overenie človeka zavolajte extraktor
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Popis rozhraní

### Middleware a extraktor

- `DEFAULT_CAPTCHA_PATH`: predvolená cesta generovania výziev `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: maximálny povolený počet bajtov záťaže rozšírenia s odpoveďou na kliknutie
- `CaptchaLayer(cap, path?)`: implementuje `@srv.Layer`, zachytáva `POST <path>`, vráti výzvu zakódovanú formátom `icode` a nastaví `Cache-Control: no-store`, súčasne vstrekuje podkladový overovací backend do nasledujúcich RPC
- `Captcha()`: typ označujúci úspešné prekonanie overovacieho kódu
- `extract_captcha(ctx)`: dekoduje odpoveď na kliknutie z `ctx.captcha_answer()` a overí ju (v rámci jednej dávky sa overí iba raz); ak chýba alebo overenie zlyhá, vygeneruje novú výzvu a vyhodí `Status(Captcha, ...)` s kódovanou záťažou

### Linkový protokol a kódovacie pomocníky

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: obalový typ pre 16-bajtové osivo overovacieho kódu pevnej dĺžky
- `WireKind` / `WireRound` / `WireChallenge`: štruktúry linkového protokolu výziev zarovnané s front-endovým `Captcha.hix`, podporujú `icode_encode()` a `icode_decode(bytes, limit?)`
- `ClickAnswer`: štruktúra odpovede odoslanej front-endom, obsahujúca `seed` a pole súradností `clicks`
- `encode_challenge(ch)`: prevádza `@captcha.Challenge` na `WireChallenge` a kóduje ho do bajtov
- `decode_click_answer(bytes)`: dekoduje odpoveď klienta a vráti `(seed, Array[@captcha.Click])`
