# demo/native

Vhodna točka izvornega HTTP-zaledja referenčne aplikacije, ki zagotavlja usmerjanje binarnih RPC vmesnikov, končno točko za preverjanje kode ter podporo operativnih parametrov izvornega procesa (ne gostuje statičnih datotek).

Ob zagonu storitev prekliče [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) in registrira preizkusne kljuke, s čimer v izvornem okolju izvaja logiko preizkusa preklopa ob odpovedi za PostgreSQL in Valkey, skladno z [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Za skupno testiranje sprednjega dela (na primer `Captcha.hix`) zaženite `bun dev` v `~/rs/any/webc` in uporabljajte skupaj s to zaledno storitvijo, ki privzeto prisluškuje na vratih `18762`.

## Konfiguracijske možnosti

Naslov prisluškovanja in cilj povezave z zalednim sistemom nadzorujte prek spremenljivk okolja:

- `HOST` in `PORT`: gostitelj in vrata za prisluškovanje, privzeto `127.0.0.1` in `18762`

- `PG_URL` in `VK_URL`: neobvezni nizovi za povezavo s PostgreSQL oziroma Valkey, ki podpirajo več naslovov enakovrednih vozlišč, ločenih z vejicami

- `REUSE_PORT` in `PIN_CPU`: preklop za ponovno uporabo vrat ter številka jedra procesorja, za katero je vezan proces

- `CTRL_UDS` in `READY_FILE`: pot do upravljalne utičnice in datoteka za obvestilo o pripravljenosti vrat, ki ju testni skripti uporabljajo za sinhronizirano čakanje na zagon storitve

## Izgradnja in testiranje

```sh
# Pripravite in zaženite izvorno zaledno storitev (privzeto prisluškuje na http://127.0.0.1:18762)
moon run --target native demo/native

# Zaženite celovite teste, ki prekrivajo demo/native in demo/cf
bun test ./demo/test.js
```
