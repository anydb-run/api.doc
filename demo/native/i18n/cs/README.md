# demo/native

Nativní vstupní bod HTTP backendu ukázkové aplikace, který poskytuje směrování binárních RPC rozhraní, endpointy pro ověřovací kódy a podporu operačních parametrů nativního procesu (neslouží k hostování statických souborů).

Při spuštění služba zavolá [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) a zaregistruje detekční háček, čímž v nativním prostředí spustí stejnou logiku detekce výpadku a přepnutí mezi uzly pro PostgreSQL a Valkey jako [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Pro společné ladění frontendu (např. `Captcha.hix`) spusťte v `~/rs/any/webc` příkaz `bun dev` a používejte ho spolu s tímto backendem, který standardně naslouchá na portu `18762`.

## Konfigurační položky

Adresu naslouchání a cíl připojení backendu lze řídit pomocí environmentálních proměnných:

- `HOST` a `PORT`: hostitel a port pro naslouchání; výchozí hodnoty jsou `127.0.0.1` a `18762`

- `PG_URL` a `VK_URL`: volitelné připojovací řetězce pro PostgreSQL / Valkey, podporují více adres ekvivalentních uzlů oddělených čárkami

- `REUSE_PORT` a `PIN_CPU`: přepínač opětovného použití portu a číslo jádra CPU pro připoutání procesu

- `CTRL_UDS` a `READY_FILE`: cesta řídicího soketu a soubor pro oznámení připravenosti, které testovací skripty používají k synchronizaci a čekání na spuštění služby

## Sestavení a testování

```sh
# Přeložte a spusťte nativní backend (standardně naslouchá na http://127.0.0.1:18762)
moon run --target native demo/native

# Spusťte end-to-end testy pokrývající demo/native i demo/cf
bun test ./demo/test.js
```
