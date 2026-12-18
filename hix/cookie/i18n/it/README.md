# hix/cookie

Middleware per emissione, rinnovo automatico ed estrazione asincrona dell'identità utente su Cookie di dispositivo stateless (nome predefinito `i`).

Ciascun identificativo di dispositivo è codificato come stringa base64url di 26 caratteri da 16 byte di casualità crittografica e 3 byte di giorni di emissione; al primo accesso viene emesso automaticamente un Cookie `HttpOnly` a lunga scadenza, che si rinnova automaticamente in rotazione all'intervallo di rinnovo e supporta il caricamento pigro on-demand dell'ID di sessione utente.

Per estrarre automaticamente il dominio registrabile eTLD+1 in base alla Public Suffix List e condividere il Cookie tra sottodominio, abbinare [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Esempio di utilizzo

Da importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Configurare il middleware ed estrarre l'identità di dispositivo e utente nelle funzioni di gestione RPC:

```moonbit
// Costruire il middleware con callback di interrogazione dell'identità utente
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Restituisce 0UL per il visitatore, un valore non nullo per l'ID utente autenticato
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Estrazione on-demand nella funzione di gestione RPC (i risultati nella stessa batch sono in cache automatica)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Specifica dell'interfaccia

### Middleware e policy di dominio

- `CookieI()`: costruisce il middleware del Cookie di dispositivo predefinito (nome `"i"`, solo dominio corrente, rinnovo predefinito di 12 giorni)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: costruisce e aggancia il callback asincrono di risoluzione dell'identità utente; quest'ultimo riceve inoltre `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: configura nome del Cookie, policy di dominio, attributo `Secure` e se fidarsi di `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: imposta l'intervallo di rinnovo e la sorgente dell'orologio
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: imposta o sostituisce il resolver asincrono dell'identità utente su un'istanza esistente
- `CookieI::wrap(next)`: implementa `@srv.Layer`, inietta l'identificativo del dispositivo e il callback di interrogazione nelle proprietà della richiesta e scrive `Set-Cookie` on-demand
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: definisce una policy `Domain` di tipo Host-Only, dominio fisso o risoluzione personalizzata

### Estrazione dell'identità e tipi di dati

- `extract_device(ctx)`: estrae il `DeviceId` della batch corrente; se il middleware non è agganciato, genera temporaneamente un nuovo identificativo
- `extract_guest_uid(ctx)`: chiama il callback di interrogazione configurato per estrarre `GuestUid` (`0` se non autenticato), condividendo la cache intra-batch con `extract_uid`
- `extract_uid(ctx)`: estrae il `Uid` dell'utente autenticato; se la query restituisce `0`, genera un errore di stato `NeedSignin`
- `DeviceId`: mette a disposizione `to_bytes()`, `to_base64()` (chiave di routing da 22 caratteri), `is_new()` e `is_renewed()`
- `Uid` / `GuestUid`: tipi wrapper dell'identità utente; l'identificativo `UInt64` si ottiene tramite `val()`
- `CookieError`: errore di validazione della configurazione, comprende `BadDomain`, `BadName` e `message()`

### Codifica e costanti ausiliarie

- `b64url_encode(data)` / `b64url_decode(str)`: codifica e decodifica base64url senza padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: funzioni ausiliarie per la normalizzazione del dominio e la validazione sintattica
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: costanti per nome predefinito del Cookie, secondi di rinnovo predefiniti, lunghezza in byte dell'identificativo di dispositivo e limite massimo di validità
