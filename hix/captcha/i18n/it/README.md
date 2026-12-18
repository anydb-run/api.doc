# hix/captcha

Middleware di captcha a selezione e incapsulamento del protocollo wire per il server RPC `hix`.

Dopo aver montato il middleware di routing HTTP, gestisce automaticamente l'invio delle domande tramite `POST /captcha` e, quando la funzione di elaborazione RPC chiama `extract_captcha`, decodifica le coordinate dei clic dell'utente dal payload esteso della richiesta in batch, invoca il controllo sottostante e, in caso di fallimento o assenza, invia automaticamente una nuova domanda e un frame di stato `Captcha`.

Per il motore sottostante di captcha a particelle, vedere [captcha](https://github.com/anydb-run/api/tree/main/captcha); per l'archiviazione senza stato dei seed basata su Valkey/Redis, vedere [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Esempio di utilizzo

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montare il middleware del captcha ed estrarre la verifica negli endpoint RPC protetti:

```moonbit
// Inizializzare l'istanza sottostante del captcha e montare il middleware (di default ascolta su POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// All'interno dell'interfaccia RPC che richiede la verifica uomo-macchina, chiamare l'estrattore
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Descrizione delle interfacce

### Middleware ed estrattore

- `DEFAULT_CAPTCHA_PATH`: percorso di default per la generazione della sfida, `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: numero massimo di byte consentito per il payload esteso della risposta al clic
- `CaptchaLayer(cap, path?)`: implementa `@srv.Layer`, intercetta `POST <path>`, restituisce una sfida codificata in `icode` e imposta `Cache-Control: no-store`; in parallelo, inietta il backend di verifica per i RPC a valle
- `Captcha()`: tipo di marcatore per il superamento del captcha
- `extract_captcha(ctx)`: decodifica la risposta al clic da `ctx.captcha_answer()` e la verifica (una sola volta per lo stesso batch); in caso di assenza o fallimento della verifica, genera una nuova sfida e lancia uno `Status(Captcha, ...)` con payload codificato

### Aiuti per il protocollo wire e la codifica

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: tipo wrapper per seed di captcha di lunghezza fissa a 16 byte
- `WireKind` / `WireRound` / `WireChallenge`: strutture del protocollo wire per le sfide, allineate con `Captcha.hix` del frontend, che supportano `icode_encode()` e `icode_decode(bytes, limit?)`
- `ClickAnswer`: struttura della risposta inviata dal frontend, contenente `seed` e un array di coordinate `clicks`
- `encode_challenge(ch)`: converte `@captcha.Challenge` in `WireChallenge` e lo codifica in byte
- `decode_click_answer(bytes)`: decodifica la risposta del client e restituisce `(seed, Array[@captcha.Click])`
