# demo/native

Startpunkt för exempelprogrammets nativa HTTP-backend, som tillhandahåller routning för binära RPC-gränssnitt, en CAPTCHA-slutpunkt samt stöd för driftparametrar för den nativa processen (statiska filer serveras inte).

Vid start anropar tjänsten [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) för att registrera en detekteringshook, vilket gör att den i den inbyggda miljön kan köra samma failover-detekteringslogik för PostgreSQL och Valkey som i [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

För att testa frontend tillsammans med backend (t.ex. `Captcha.hix`), kör `bun dev` i `~/rs/any/webc` och använd den tillsammans med denna backendtjänst, som som standard lyssnar på port `18762`.

## Konfigurationsalternativ

Styr lyssningsadressen och backendens anslutningsmål via miljövariabler:

- `HOST` och `PORT`: värd och port som tjänsten lyssnar på, som standard `127.0.0.1` respektive `18762`

- `PG_URL` och `VK_URL`: valfria anslutningssträngar för PostgreSQL/Valkey, med stöd för flera peer-nodadresser separerade med kommatecken

- `REUSE_PORT` och `PIN_CPU`: brytare för portåteranvändning samt CPU-kärnbindingnummer

- `CTRL_UDS` och `READY_FILE`: sökväg för kontroll-socket respektive fil för beredskapssignal, för att testskript kan vänta synkroniserat på att tjänsten startar

## Byggning och testning

```sh
# Kompilera och starta den nativa backendservern (lyssnar som standard på http://127.0.0.1:18762)
moon run --target native demo/native

# Kör end-to-end-tester som täcker demo/native och demo/cf
bun test ./demo/test.js
```
