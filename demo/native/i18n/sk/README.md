# demo/native

Natívny vstupný bod HTTP backendu ukážkovej aplikácie, ktorý poskytuje smerovanie binárnych RPC rozhraní, koncové body pre overovacie kódy a podporu parametrov prevádzky natívneho procesu (nesprístupňuje statické súbory).

Po spustení služba zavolá [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) a zaregistruje detekčné háčky, vďaka čomu v natívnom prostredí spúšťa rovnakú logiku detekcie výpadku a prepínania záloh PostgreSQL a Valkey ako [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Pri spoločnom ladení frontendu (napr. `Captcha.hix`) spustite v priečinku `~/rs/any/webc` príkaz `bun dev` a používajte ho spolu s týmto backendom, ktorý predvolene počúva na porte `18762`.

## Konfiguračné položky

Adresu počúvania a cieľ pripojenia backendu možno ovládať prostredníctvom environmentálnych premenných:

- `HOST` a `PORT`: hostiteľ a port, na ktorých backend počúva; predvolene `127.0.0.1` a `18762`

- `PG_URL` a `VK_URL`: voliteľné pripojovacie reťazce PostgreSQL / Valkey, podporujúce viacero adries rovnocenných uzlov oddelených čiarkou

- `REUSE_PORT` a `PIN_CPU`: prepínač opätovného použitia portu a číslo jadra CPU pre pripútanie

- `CTRL_UDS` a `READY_FILE`: cesta ovládacieho soketu a súbor so signalizáciou pripravenosti portu; testovacie skripty ich používajú na synchronné čakanie na spustenie služby

## Tvorba a testovanie

```sh
# Skompilujte a spustite natívny backend (predvolene počúva na http://127.0.0.1:18762)
moon run --target native demo/native

# Spustenie end-to-end testov pokrývajúcich demo/native a demo/cf
bun test ./demo/test.js
```
