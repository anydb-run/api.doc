# demo/native

Ulazna točka izvornog HTTP pozadinskog sloja primjerne aplikacije; pruža rutiranje binarnih RPC sučelja, krajnju točku za captcha te podršku za operativne parametre izvornog procesa (ne hostira statične datoteke).

Servis pri pokretanju poziva [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) radi registracije čepa za provjeru, čime u izvornom okruženju izvršava istu logiku provjere prekida i prebacivanja za PostgreSQL i Valkey kao [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Za zajedničko testiranje prednjeg sloja (npr. `Captcha.hix`) pokrenite `bun dev` u `~/rs/any/webc` i koristite u paru s ovom pozadinskom uslugom koja se standardno osluškuje na priključku `18762`.

## Stavke konfiguracije

Adresu osluškivanja i odredište veze s pozadinom postavite putem okolišnih varijabli:

- `HOST` i `PORT`: domaćin i priključak za osluškivanje, standardno `127.0.0.1` i `18762`

- `PG_URL` i `VK_URL`: opcionalne niske za povezivanje s PostgreSQLom / Valkeyjem, uz podršku za više adresa ravnopravnih čvorova odvojenih zarezima

- `REUSE_PORT` i `PIN_CPU`: prekidač za ponovnu uporabu luke te oznaka jezgre CPU-a za vezanje procesa

- `CTRL_UDS` i `READY_FILE`: putanja do upravljačkog soketa i datoteka za obavijest o spremnoj luci, koje testni skripti koriste za sinhronizirano čekanje pokretanja servisa

## Izrada i testiranje

```sh
# Kompajlirajte i pokrenite izvornu pozadinu (standardno osluškuje http://127.0.0.1:18762)
moon run --target native demo/native

# Pokrenite testiranje kraja do kraja koje obuhvaća demo/native i demo/cf
bun test ./demo/test.js
```
