# demo/native

Native HTTP-backend-inngang for eksempelapplikasjonen, med rutetelling for binære RPC-grensesnitt, captcha-endepunkter og driftsparametre for den native prosessen (hoster ikke statiske filer).

Når tjenesten startes, kalles [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) for å registrere en deteksjonshook, slik at den i et native miljø kjører samme feilbyttingdeteksjon for PostgreSQL og Valkey som [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

For frontend-kobling (f.eks. `Captcha.hix`) skal du kjøre `bun dev` i `~/rs/any/webc` og bruke den lokale bakketjenesten som som standard lytter på port `18762`.

## Konfigurasjonsalternativer

Kontroller lytteadresse og bakkeendepunkt via miljøvariabler:

- `HOST` og `PORT`: verten og porten som det lyttes på, standard `127.0.0.1` og `18762`

- `PG_URL` og `VK_URL`: Valgfrie tilkoblingsstrenger for PostgreSQL/Valkey, med støtte for flere likeverdige nodeadresser skilt med komma

- `REUSE_PORT` og `PIN_CPU`: Bryter for portgjenbruk samt CPU-kjernebindingsnummer

- `CTRL_UDS` og `READY_FILE`: Stien til kontroll-socketen og klarstatusvarslingfilen, slik at testskript kan vente synkront på at tjenesten starter

## Bygging og testing

```sh
# Kompiler og start den native bakken (lytter som standard på http://127.0.0.1:18762)
moon run --target native demo/native

# Kjøre ende-til-ende-tester som dekker demo/native og demo/cf
bun test ./demo/test.js
```
