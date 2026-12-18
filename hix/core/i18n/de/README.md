# hix/core

Die RPC-Kern-Laufzeitumgebung des `hix`-Servers, zuständig für die Dekodierung von Stapelanfragen, die parallele Planung von Unteraufrufen und das streamweise Zurückschreiben von Antwortframes in der Reihenfolge ihres Abschlusses.

Koordiniert das Schreiben von `Set-Cookie` und Antwort-Headern über eine Antwort-Header-Schreibsperre. Wiederverwendet über einen Stapelkontext-Cache asynchron extrahierte Ergebnisse wie Identitäten und Bestätigungs-Codes innerhalb desselben Stapels und bricht unfertige Aufgaben automatisch ab, wenn der Client die Verbindung trennt oder ein Timeout eintritt.

Die Definition des Online-Kommunikationsprotokolls findet sich unter [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), die HTTP-Service-Basis unter [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` implementieren und als HTTP-Service mounten:

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // Mehrere Aufrufe innerhalb desselben Stapels teilen sich das Ergebnis desselben Extraktors
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Nach der Deklaration von `writes_head` können Antwort-Header und Cookies sicher geschrieben werden
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// An den Router mounten und die Stapelverarbeitungsparameter konfigurieren
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Schnittstellenbeschreibung

### Service-Planung und Konfiguration

- `RpcHandler`: Merkmal für die Verteilung von Server-Endpunkten, enthält `func_meta(func_id)` sowie den asynchronen `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: Statische Planungs-Metadaten für Funktionen, mit den Feldern `is_stream`, `writes_head` und `name`. Standardwerte können mit `FuncMeta::default()` erstellt werden.
- `RpcConfig`: Konfiguration für Stapelbegrenzungen und Timeouts, enthält `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` und `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: Berechnet die maximale Anfragelänge in Bytes einschließlich des Overheads für Metadaten.
- `RpcService(handler, cfg?)`: Kapselt `RpcHandler` als `@srv.Service`, empfängt `PUT`-Stapelanfragen und gibt Frames streamweise zurück.
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: Standard-Timeout in Millisekunden für das Warten auf die Schreibsperre für Antwort-Header.

### Stapelkontext und Extraktoren

- `Ctx(req, extra_li?, resp_headers?)`: Ausführungscontext, der für eine einzelne HTTP-Stapelanfrage gemeinsam genutzt wird.
- `Ctx::extract(key, loader)`: Führt den `loader` für einen typisierten Schlüssel `ExtKey[T]` innerhalb desselben Stapels nur einmal aus und zwischenspeichert das Ergebnis oder den Fehler.
- `ExtKey()`: Weist einen global eindeutigen Typschlüssel für Stapel-Extraktoren zu.
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Lesen die zugrunde liegenden Anfrage-Header, den Hostnamen, die aufgelöste Client-IP, Anfrage-Attribute und Umgebungsvariablen.
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Lesen den Stapel-Erweiterungspayload oder die Antwort auf einen Bestätigungs-Code entsprechend dem Typ-Byte.
- `Ctx::resp_headers()`: Gibt die Sammlung von Antwort-Headern zurück, die nach dem Aufheben der Schreibsperre gesendet werden.
- `ClientIp` / `extract_client_ip(ctx)`: Extrahiert die Client-IP, die durch `@mw.RealIp` oder die Auflösung der Gegenstellenadresse ermittelt wurde. `to_string()` konvertiert sie in einen String.
- `SetHeader(ctx)`: Stellt `set(name, value)` und `append(name, value)` zum Schreiben von Antwort-Headern bereit.
- `SetCookie(ctx)`: Stellt `set(attr)`, `set_max(name, value, domain?)` und `del(name, domain?)` zum Schreiben von `Set-Cookie` bereit.

### Antwortframes und streamweises Senden

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Sendet einen Erfolgsstatus-Frame bzw. einen Frame mit einem in `icode` kodierten Rückgabewert.
- `FrameTx::send_err(err)`: Sendet einen Anwendungsfehler-Frame mit einem in `icode` kodierten Fehlerwert.
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Sendet einen Frame mit dem angegebenen Protokollstatus und hebt die Schreibsperre automatisch auf.
- `FrameTx::release_head()` / `FrameTx::is_closed()`: Hebt die Schreibsperre manuell auf oder prüft, ob der Client die Verbindung bereits getrennt hat.
- `StreamTx(tx)`: Kapselt `FrameTx` als streamweiser Sender auf der Serverseite und stellt `send(item)`, `send_raw(payload)` sowie `is_closed()` bereit.
- `StatusError`: Eine von Extraktoren oder Hilfslogik ausgelöste Statusausnahme. Enthält `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` und `message()`.
