# hix/captcha

Point-and-Click-Captcha-Middleware und Wire-Protokoll-Kapselung für den `hix`-RPC-Server.

Nach dem Einhängen der HTTP-Router-Middleware wird `POST /captcha` automatisch für die Captcha-Aufgabenbereitstellung verarbeitet. Beim Aufruf von `extract_captcha` in der RPC-Verarbeitungsfunktion werden die Klickkoordinaten des Nutzers aus der erweiterten Nutzlast der Stapelanfrage dekodiert, die zugrunde liegende Verifizierung aufgerufen und bei Fehlschlag oder fehlenden Daten automatisch eine neue Aufgabe sowie ein `Captcha`-Statusframe bereitgestellt.

Die zugrunde liegende Partikel-Captcha-Engine ist unter [captcha](https://github.com/anydb-run/api/tree/main/captcha) zu finden. Die zustandslose Seed-Speicherung auf Basis von Valkey/Redis befindet sich unter [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Die Captcha-Middleware einhängen und die Verifizierung an geschützten RPC-Endpunkten extrahieren:

```moonbit
// Instanz der zugrunde liegenden Captcha-Engine initialisieren und Middleware einhängen (standardmäßig auf POST /captcha lauschen)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Den Extraktor innerhalb von RPC-Schnittstellen aufrufen, die eine Mensch-Maschine-Verifizierung erfordern
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Schnittstellenbeschreibung

### Middleware und Extraktor

- `DEFAULT_CAPTCHA_PATH`: Standardpfad für die Herausforderungsgenerierung `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Maximale zulässige Byteanzahl für die erweiterte Nutzlast der Klickantwort
- `CaptchaLayer(cap, path?)`: Implementiert `@srv.Layer`, fängt `POST <path>` ab, gibt eine mit `icode` kodierte Herausforderung zurück und setzt `Cache-Control: no-store`. Gleichzeitig wird für nachgelagerte RPCs ein Verifizierungs-Backend injiziert.
- `Captcha()`: Markierungstyp für ein bestandenes Captcha
- `extract_captcha(ctx)`: Dekodiert die Klickantwort aus `ctx.captcha_answer()` und verifiziert sie (innerhalb desselben Stapels nur einmal). Bei fehlender Antwort oder fehlgeschlagener Verifizierung wird eine neue Herausforderung generiert und ein `Status(Captcha, ...)` mit kodierter Nutzlast ausgelöst.

### Wire-Protokoll und Kodierungshilfsfunktionen

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Wrapper-Typ für einen Captcha-Seed fester Länge von 16 Bytes
- `WireKind` / `WireRound` / `WireChallenge`: Wire-Protokoll-Strukturen für Herausforderungen, abgestimmt auf `Captcha.hix` im Frontend. Unterstützen `icode_encode()` und `icode_decode(bytes, limit?)`.
- `ClickAnswer`: Struktur für die vom Frontend übermittelte Antwort, enthält `seed` und ein `clicks`-Koordinaten-Array
- `encode_challenge(ch)`: Wandelt `@captcha.Challenge` in `WireChallenge` um und kodiert das Ergebnis als Bytes
- `decode_click_answer(bytes)`: Dekodiert die Client-Antwort und gibt `(seed, Array[@captcha.Click])` zurück
