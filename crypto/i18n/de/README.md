# crypto

In reiner MoonBit implementierte Erweiterungsbibliothek für kryptografische Primitive und Zufallsbytes, die sowohl Native- als auch Wasm-GC-Ziele unterstützt und keine Abhängigkeit von in die Laufzeit eingebauten Kryptografie-Bindings erfordert.

Umfasst SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 und konstanten Zeitvergleich und deckt die Anforderungen an PostgreSQL-SCRAM-SHA-256/MD5-Authentifizierung sowie Prüfsummen-Kodierung ab; Zufallsbytes werden auf der Native-Seite über die Plattform-Kryptografie-Schnittstelle aus der Systementropiequelle gelesen, in Wasm-GC-Hostumgebungen wie Cloudflare Workers kann die Host-Zufallsquelle per Hook injiziert werden.

## Verwendung

In `moon.pkg` importieren:

```moonbit
import {
  "anydb/api/crypto",
}
```

Prüfsummen berechnen, Schlüssel ableiten und einen konstanten Zeitvergleich durchführen:

```moonbit
// SHA-256- und HMAC-SHA256-Prüfsummen berechnen
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// PBKDF2-Schlüsselableitung gemäß den SCRAM-SHA-256-Regeln durchführen
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Konstanten Zeitvergleich nutzen, um zeitliche Seitenkanal-Angriffe zu vermeiden
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

In Umgebungen ohne Betriebssystem-Zufallsgerät (z. B. Cloudflare Workers) beim Start die Host-Zufallsquelle registrieren:

```moonbit
// Kryptografischen Zufallsbytes-Generator des Hosts injizieren
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Schnittstellenbeschreibung

### Prüfsummen- und Authentifizierungsalgorithmen

- `sha256(data)` / `sha256_hex(data)`: SHA-256-Rohbytes oder Hexadezimalzeichenfolge berechnen
- `sha1(data)` / `sha1_hex(data)`: SHA-1-Rohbytes oder Hexadezimalzeichenfolge berechnen (z. B. für Skript-Prüfsummen und Handshake-Berechnungen)
- `hmac_sha256(key, msg)`: HMAC-SHA256-Nachrichtenauthentifizierungscode berechnen
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256-ableiteten Schlüssel berechnen
- `md5(data)` / `md5_hex(data)`: MD5-Prüfsumme berechnen, für die herkömmliche PostgreSQL-MD5-Authentifizierung
- `constant_time_eq(a, b)`: Konstanter Zeitvergleich für gleichlange Byteschnitte

### Kodierung und kryptografisch sichere Zufallszahlen

- `hex_encode(data)` / `hex_decode(str)`: Hexadezimal-Kodierung in Kleinschreibung und strenge ASCII-Dezodierung mit gerader Länge; bei ungültigem Format wird `CryptoError` ausgelöst
- `base64_encode(data)` / `base64_decode(str)`: Standard-Base64-Kodierung und -Decodierung; bei Formatfehlern wird `CryptoError` ausgelöst
- `base64url_encode(data)` / `base64url_decode(str)`: Ungepolsterter URL-sicherer Base64 (RFC 4648); prüft End-Bits und löst bei ungültiger Eingabe `CryptoError` aus
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Sichere Zufallsbytes abrufen, benutzerdefinierte Zufallsquellen-Hooks registrieren und prüfen, ob die aktuelle Umgebung über einen verfügbaren CSPRNG verfügt

Quellcode und Unit-Tests siehe [crypto](https://github.com/anydb-run/api/tree/main/crypto).
