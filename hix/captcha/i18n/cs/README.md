# hix/captcha

Middleware pro klikací ověřovací kód a obalování linkového protokolu pro RPC server `hix`.

Po namontování middleware pro směrování HTTP se automaticky zpracovává odesílání úloh na `POST /captcha` a při volání `extract_captcha` v RPC zpracovatelské funkci se ze rozšířeného zatížení hromadných požadavků dekódují souřadnice kliknutí uživatele, zavolá se podřízené ověření a v případě selhání nebo chybějících údajů se automaticky odešle nová úloha a rámec stavu `Captcha`.

Podřízený engine částicového ověřovacího kódu viz [captcha](https://github.com/anydb-run/api/tree/main/captcha), bezstavové uložení osiva založené na Valkey/Redis viz [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Příklad použití

Importujte v `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Namontujte middleware pro ověřovací kód a extrahujte ověření v chráněném RPC koncovém bodě:

```moonbit
// Inicializujte instanci podřízeného ověřovacího kódu a namontujte middleware (výchoze naslouchá na POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Uvnitř RPC rozhraní vyžadujícího ověření člověk–stroj zavolejte extraktor
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Popis rozhraní

### Middleware a extraktor

- `DEFAULT_CAPTCHA_PATH`: Výchozí routovací cesta pro generování výzvy `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Maximální povolený počet bajtů rozšířeného zatížení odpovědi na kliknutí
- `CaptchaLayer(cap, path?)`: Implementuje `@srv.Layer`, zachycuje `POST <path>`, vrací výzvu zakódovanou formátem `icode` a nastavuje `Cache-Control: no-store`, zároveň do podřízeného RPC vstřikuje backend pro ověření
- `Captcha()`: Typ označující úspěšné překonání ověřovacího kódu
- `extract_captcha(ctx)`: Ze `ctx.captcha_answer()` dekóduje odpověď na kliknutí a ověří ji (v rámci stejné dávky se ověřuje pouze jednou); pokud chybí nebo ověření selže, vygeneruje novou výzvu a vyhodí `Status(Captcha, ...)` s kódovaným zatížením

### Linkový protokol a kódovací pomocníky

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Obalový typ pro 16bajtové osivo ověřovacího kódu pevné délky
- `WireKind` / `WireRound` / `WireChallenge`: Struktury linkového protokolu pro výzvy sladěné s front-endovým `Captcha.hix`, podporují `icode_encode()` a `icode_decode(bytes, limit?)`
- `ClickAnswer`: Struktura odpovědi odeslaná front-endem, obsahuje `seed` a pole souřadnic `clicks`
- `encode_challenge(ch)`: Převádí `@captcha.Challenge` na `WireChallenge` a kóduje ho do bajtů
- `decode_click_answer(bytes)`: Dekóduje odpověď klienta a vrací `(seed, Array[@captcha.Click])`
