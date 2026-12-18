# demo/native

Det native HTTP-backend-endpoint for eksempelapplikationen, der tilbyder routing til binære RPC-grænseflader, captcha-endpoints samt understøttelse af native procesdriftsparametre (hoster ikke statiske filer).

Tjenesten kalder ved opstart [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) for at registrere et overvågningshook, hvorigen den i native miljø kører samme failover-overvågningslogik for PostgreSQL og Valkey som i [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Ved frontend-samarbejdsafprøvning (f.eks. `Captcha.hix`) skal du køre `bun dev` i `~/rs/any/webc` og bruge det sammen med denne backend-tjeneste, der som standard lytter på port `18762`.

## Konfigurationsindstillinger

Kontrol af lytteadresse og backend-forbindelsesmål via miljøvariabler:

- `HOST` og `PORT`: lytte-vært og port, standardværdierne er `127.0.0.1` og `18762`

- `PG_URL` og `VK_URL`: Valgfrie forbindelsesstrenge til PostgreSQL/Valkey, understøtter adskillelse af flere peer-nodadresser med komma

- `REUSE_PORT` og `PIN_CPU`: Veksel til portgenbrug samt CPU-kernenummer til binding

- `CTRL_UDS` og `READY_FILE`: Sti til kontrol-socket samt fil til meddelelse om klar port, som tests scripts kan bruge til synkront at vente på tjenestens opstart

## Bygning og test

```sh
# Kompilér og start den native backend (lytter som standard på http://127.0.0.1:18762)
moon run --target native demo/native

# Kør end-to-end-testen, der dækker demo/native og demo/cf
bun test ./demo/test.js
```
