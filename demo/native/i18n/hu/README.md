# demo/native

A mintaalkalmazás natív HTTP háttérrendszer-bejárata, amely bináris RPC API útvonalazást, ellenőrzőjegy-végpontokat és natív folyamatüzemeltetési paramétereket kínál (nem szolgál ki statikus fájlokat).

A szolgáltatás indításkor a [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) segítségével regisztrálja a szondázási horgokat, így natív környezetben is a [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) moduléval megegyező PostgreSQL- és Valkey-feladatátvételi szondázási logika fut.

Az előlapi közös hibakereséshez (pl. a `Captcha.hix`) futtassa a `bun dev` parancsot a `~/rs/any/webc` könyvtárban, és használja együtt a háttérrendszer-szolgáltatással, amely alapértelmezés szerint a `18762` porton figyel.

## Konfigurációs beállítások

A figyelési cím és a háttérrendszer-cél konfigurálása környezeti változókkal:

- `HOST` és `PORT`: a figyelési host és port, alapértelmezés szerint `127.0.0.1` és `18762`

- `PG_URL` és `VK_URL`: opcionális PostgreSQL / Valkey kapcsolati karakterláncok; több egyenrangú csomópont címe vesszővel elválasztva adható meg

- `REUSE_PORT` és `PIN_CPU`: a portújrahasznosítás kapcsolója, illetve a CPU-maghoz kötés magjának sorszáma

- `CTRL_UDS` és `READY_FILE`: a vezérlő socket elérési útja, illetve a készenléti portot jelző értesítési fájl; a tesztszkriptek ezekkel várhatnak szinkronizáltan a szolgáltatás elindulására

## Build és tesztelés

```sh
# A natív backend fordítása és indítása (alapértelmezés szerint a http://127.0.0.1:18762 címen figyel)
moon run --target native demo/native

# A demo/native és a demo/cf modulokat lefedő végpontok közötti tesztek futtatása
bun test ./demo/test.js
```
