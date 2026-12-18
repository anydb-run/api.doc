# hix/wire

Definition des binären RPC-Protokolls für `hix` und eine Zero-Copy-Bibliothek zur Kodierung und Dekodierung von Frames.

Definiert das Protokollformat für Batch-Anfragen des Clients (`CallLi`, kodiert mit `icode`) sowie für gestreamte Antwort-Frames des Servers (`Frame`). Enthält integrierte Kodierung und Dekodierung von vorzeichenlosen, variablen Ganzzahlen nach LEB128, eine Zuordnung von Status-Enums sowie eine Prüfung der Batch-Grenzen.

Die Implementierung der Laufzeitsteuerung finden Sie unter [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Batch-Anfragen erstellen, validieren und Antwort-Frames kodieren bzw. dekodieren:

```moonbit
// Batch-Aufruf mit erweiterten Daten erstellen und Grenzen validieren
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// Frames kodieren und gestreamt durchlaufen
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Schnittstellenbeschreibung

### Batch-Anfragen und Erweiterungen

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Beschreibung der Batch-Aufrufe, die in einer einzelnen HTTP-Anfrage übertragen werden. Unterstützt die Prüfung der Parameter-Gültigkeit über `icode_encode()`, `icode_decode(bytes, limit?)` sowie `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: Erweiterte Nutzlast, die der gesamten Batch-Anfrage hinzugefügt wird. Die Felder lauten `kind` und `data`
- `ExtraKind`: Enum für Erweiterungstypen. Aktuell stehen `CaptchaAnswer` sowie die Konvertierungsmethode `to_byte()` zur Verfügung
- `EXTRA_CAPTCHA_ANSWER`: Byte-Konstante für den Erweiterungstyp der Captcha-Antwort
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Standardwerte für die Obergrenze pro Batch-Aufruf, die maximale Länge eines einzelnen Parameters bzw. die maximale Gesamtlänge der Anfrage

### Antwort-Frames und Zustandsautomat

- `Frame(call_id, state, payload)`: Struktur eines einzelnen RPC-Antwort-Frames im Format `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: Kodiert den Frame als `Bytes` oder fügt ihn direkt an `@buf.ByteBuf` an
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Dekodiert ab einem angegebenen Versatz einen einzelnen Frame bzw. einen Zero-Copy-Slice der Nutzlast und gibt den Versatz des nächsten Frames zurück
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Dekodiert alle Antwort-Frames oder durchläuft sie frameweise mittels eines Callbacks (vorzeitiger Abbruch, wenn der Callback `false` zurückgibt)
- `State`: Enum für Frame-Zustände: `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`. Bietet `to_byte()`, `from_byte(b)` sowie `is_terminal()`
- `FrameError`: Typ für Fehler bei der Frame-Dekodierung. Enthält `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` sowie `message()`
