# crypto

Libreria di primitivi crittografici e di estensione per byte casuali implementata interamente in MoonBit, compatibile sia con il target Native che con Wasm-GC, senza dipendere da binding crittografici integrati nel runtime.

Copre SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 e il confronto a tempo costante, soddisfacendo le esigenze di autenticazione PostgreSQL SCRAM-SHA-256 / MD5 e di codifica dei digest; per i byte casuali, la versione Native legge la sorgente di entropia del sistema tramite le interfacce crittografiche della piattaforma, mentre in ambienti host Wasm-GC come Cloudflare Workers è possibile iniettare tramite hook una sorgente di casualità fornita dall'host.

## Esempio d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Calcolare il digest di un messaggio, derivare una chiave ed eseguire un confronto a tempo costante:

```moonbit
// Calcolare i digest SHA-256 e HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Eseguire la derivazione della chiave PBKDF2 secondo le regole di SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Usare il confronto a tempo costante per evitare canali laterali basati sulla temporizzazione
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

In ambienti privi di dispositivi di casualità del sistema operativo (come Cloudflare Workers), registrare la sorgente di casualità dell'host all'avvio:

```moonbit
// Iniettare un generatore di byte casuali a livello crittografico fornito dall'host
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Descrizione delle interfacce

### Algoritmi di digest e autenticazione

- `sha256(data)` / `sha256_hex(data)`: calcolano rispettivamente il digest SHA-256 in byte grezzi o come stringa esadecimale
- `sha1(data)` / `sha1_hex(data)`: calcolano rispettivamente il digest SHA-1 in byte grezzi o come stringa esadecimale (ad esempio per la verifica del digest degli script e i calcoli dell'handshake)
- `hmac_sha256(key, msg)`: calcola il codice di autenticazione del messaggio HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: calcola la chiave derivata tramite PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: calcolano il digest MD5, da utilizzare per l'autenticazione MD5 tradizionale di PostgreSQL
- `constant_time_eq(a, b)`: esegue un confronto a tempo costante tra due slice di byte di lunghezza fissa

### Codifica e casualità sicura

- `hex_encode(data)` / `hex_decode(str)`: codifica in esadecimale minuscolo e decodifica da stringhe esadecimali ASCII a lunghezza strettamente pari; in caso di formato non valido, lancia `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: codifica e decodifica in Base64 standard; in caso di formato non valido, lancia `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: codifica e decodifica in Base64 URL-safe senza padding (RFC 4648); verifica i bit finali e, in caso di input non valido, lancia `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: ottengono rispettivamente byte casuali sicuri, registrano un hook per una sorgente di casualità personalizzata e verificano se l'ambiente corrente dispone di un CSPRNG funzionante

Il codice sorgente e i test unitari sono disponibili in [crypto](https://github.com/anydb-run/api/tree/main/crypto).
