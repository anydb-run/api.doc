# demo/native

Parauga lietotnes natīvais HTTP backend ieejas punkts, kas nodrošina binārās RPC saskarnes maršrutēšanu, verifikācijas kodu galapunktus un natīvā procesa uzturēšanas parametru atbalstu (statiskie faili netiek hostēti).

Palaišanas laikā pakalpojums izsauc [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) reģistrēto pārbaudes āķi, lai natīvā vidē izpildītu tādu pašu PostgreSQL un Valkey kļūdu pārslēgšanas pārbaudes loģiku kā [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Frontend kopīgai testēšanai (piem., `Captcha.hix`) lūdzu, palaidiet `bun dev` katalogā `~/rs/any/webc` un izmantojiet to kopā ar šo backend pakalpojumu, kas noklusējumā klausās portā `18762`.

## Konfigurācijas elementi

Izmantojiet vides mainīgos, lai kontrolētu klausīšanās adresi un backend savienojuma mērķi:

- `HOST` un `PORT`: klausīšanās hoste un ports, noklusējumā `127.0.0.1` un `18762`

- `PG_URL` un `VK_URL`: neobligātas PostgreSQL / Valkey savienojuma virknes; atbalsta vairāku līdzvērtīgo mezglu adreses, kas norādītas ar komatiem

- `REUSE_PORT` un `PIN_CPU`: portu atkārtotas izmantošanas pārslēdzis un piesaistāmā CPU kodola numurs

- `CTRL_UDS` un `READY_FILE`: vadības soketa ceļš un gatavības porta paziņojuma fails, ar kuriem testa skripti var sinhroni gaidīt pakalpojuma palaišanu

## Kompilēšana un testēšana

```sh
# Kompilējiet un palaidiet natīvo backend (noklusējumā klausās http://127.0.0.1:18762)
moon run --target native demo/native

# Palaist galu galu testus, kas aptver demo/native un demo/cf
bun test ./demo/test.js
```
