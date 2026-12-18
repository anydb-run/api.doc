# demo/app

Das zentrale Routen-Assemblierungspaket der plattformübergreifenden Full-Stack-Beispielanwendung, unterstützt den Betrieb unter Native und Cloudflare Workers.

Integriert die vom Code-Generator erzeugten RPC-Dienste `/todo` und `/probe`, den Health-Check-Endpunkt `/health` sowie Middlewares für Klick-Captcha, Geräte-Cookies, Request-Body-Begrenzung, CORS, echte IP-Ermittlung und Tracing-Logs.

Beispielschnittstellendefinitionen unter [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) und [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), generierter Code unter [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Routendienst erstellen und am übergeordneten HTTP-Server anhängen:

```moonbit
// Dienstinstanz mit dem standardmäßigen Captcha-Speicher im Arbeitsspeicher erstellen
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// oder einen benutzerdefinierten Captcha-Speicher explizit übergeben (z. B. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Integrierte Tests über alle Endpunkte ausführen, um Health-Check, Captcha, Batch-RPC, Streaming-Push und Probe-Schnittstelle zu verifizieren:

```bash
moon test demo/app
```

## Schnittstellenbeschreibung

- `DEFAULT_BODY_LIMIT`: Standardmäßiges Byte-Limit für den Request-Body, fest auf 1 MiB gesetzt
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Erzeugt einen vollständigen `@srv.Service` mit Captcha-Speicher im Arbeitsspeicher; wird kein Salt gültiger Länge übergeben, wird automatisch ein zufälliges generiert
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Erzeugt den Routendienst mit einem beliebigen Speicher-Backend, das `@captcha.Store` implementiert, und hängt nacheinander den Health-Check, die generierten RPC-Routen sowie `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` an
- `reset_demo_state()`: Setzt den Todo-Speicherzustand im Demo-Arbeitsspeicher zurück (zur Testisolierung)
