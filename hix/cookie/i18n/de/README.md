# hix/cookie

Stateloses Device-Cookie-Middleware (Standardname `i`) für die Ausstellung, automatische Erneuerung und asynchrone Extraktion der Benutzeridentität.

Jeder Device-Identifier wird aus 16 Bytes kryptografischer Zufallszahlen und 3 Bytes für die Anzahl der Ausstellungstage zu einer 26-stelligen base64url-Zeichenkette kodiert. Beim ersten Zugriff wird automatisch ein `HttpOnly`-Cookie mit langer Gültigkeitsdauer ausgestellt; nach Erreichen des Erneuerungsintervalls erfolgt eine rollierende Auto-Erneuerung. Zusätzlich wird die bei Bedarf lazy geladene Benutzer-Sitzungs-ID unterstützt.

Zur automatischen Extraktion des registrierbaren Domain-Namens (eTLD+1) auf Basis der Public Suffix List für die Cookie-Freigabe über Subdomains hinweg wird die Kombination mit [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) empfohlen.

## Verwendung

In `moon.pkg` importieren:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Middleware konfigurieren und Device- und Benutzeridentität in der RPC-Verarbeitungsfunktion extrahieren:

```moonbit
// Middleware mit Callback für die Benutzeridentitätsabfrage instanziieren
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL bezeichnet einen Gast; ein nicht-null Wert entspricht einer angemeldeten Benutzer-ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Bei Bedarf in der RPC-Verarbeitungsfunktion extrahieren (Ergebnisse werden innerhalb desselben Batches automatisch gecacht)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Schnittstellenbeschreibung

### Middleware und Domänenrichtlinie

- `CookieI()`: Erzeugt eine Standard-Device-Cookie-Middleware (Name `"i"`, nur aktuelle Domäne, Standard-Erneuerung nach 12 Tagen)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Erzeugt und registriert einen asynchronen Callback für die Benutzeridentitätsauflösung; die zweite Variante empfängt zusätzlich `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Konfiguration von Cookie-Name, Domänenrichtlinie, `Secure`-Attribut und ob `X-Forwarded-Host` vertrauenswürdig behandelt wird
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Setzt das Erneuerungsintervall und die Uhrzeitquelle
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Setzt oder ersetzt den asynchronen Benutzeridentitätsauflöser für eine bestehende Instanz
- `CookieI::wrap(next)`: Implementiert `@srv.Layer`, injiziert den Device-Identifier und den Abfrage-Callback in die Request-Eigenschaften und schreibt bei Bedarf `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definiert die `Domain`-Richtlinie als Host-Only, feste Domäne oder benutzerdefinierte Auflösung

### Identitätsauswertung und Datentypen

- `extract_device(ctx)`: Extrahiert den `DeviceId` des aktuellen Batches; falls keine Middleware registriert ist, wird ein neuer Identifier temporär generiert
- `extract_guest_uid(ctx)`: Ruft den konfigurierten Abfrage-Callback auf, um den `GuestUid` zu extrahieren (bei nicht angemeldetem Zustand `0`), und teilt den Batch-Cache mit `extract_uid`
- `extract_uid(ctx)`: Extrahiert die `Uid` eines angemeldeten Benutzers; liefert die Abfrage `0` zurück, wird ein `NeedSignin`-Statusfehler ausgelöst
- `DeviceId`: Bietet `to_bytes()`, `to_base64()` (22-stelliger Routing-Schlüssel), `is_new()` und `is_renewed()`
- `Uid` / `GuestUid`: Wrapper-Typen für die Benutzeridentität; der `UInt64`-Identifier wird über `val()` abgerufen
- `CookieError`: Konfigurationsvalidierungsfehler, enthält `BadDomain`, `BadName` und `message()`

### Kodierung und Konstanten-Hilfsmittel

- `b64url_encode(data)` / `b64url_decode(str)`: base64url-Kodierung und -Decodierung ohne Padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Hilfsfunktionen zur Domänennormalisierung und Syntaxvalidierung
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstanten für Standard-Cookie-Name, Standard-Erneuerungssekunden, Identifier-Byteanzahl und maximale Gültigkeitsdauer
