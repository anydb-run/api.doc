# demo/native

Näidiserakenduse kohaliku HTTP-taustsüsteemi sissepääs, mis pakub binaarsete RPC-liideste marsruutimist, kontrollkoodi lõpppunkte ning kohaliku protsessi hooldusparameetrite tuge (staatilisi faile ei hostita).

Teenuse käivitamisel kutsutakse [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) avastamishüppiku registreerimiseks, et kohalikus keskkonnas käivitada [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) omaga identne PostgreSQLi ja Valkey tõrkekindla ümberlülitamise avastamisloogika.

Frontendi kooskatsetamiseks (nt `Captcha.hix`) käivitage `~/rs/any/webc` kataloogis `bun dev` ja kasutage seda koos kohaliku taustsüsteemi teenusega, mis vaikimisi kuulab sadamat `18762`.

## Konfiguratsioonielemendid

Kulamisaadressi ja taustsüsteemi ühendusobjekti saab hallata keskkonnamuutujatega:

- `HOST` ja `PORT`: kuulatav host ja port, vaikimisi `127.0.0.1` ja `18762`

- `PG_URL` ja `VK_URL`: valikulised PostgreSQLi / Valkey ühendusstrüngid, mis toetavad mitme samaväärse sõlme aadressi komaga eraldamist

- `REUSE_PORT` ja `PIN_CPU`: pordi taaskasutamise lüliti ja CPU tuuma sidumise number

- `CTRL_UDS` ja `READY_FILE`: kontrolli soketi tee ning valmisolekufail, mida testiskriptid kasutavad teenuse käivitumise sünkroonseks ootamiseks

## Koostamine ja testimine

```sh
# Kompileerige ja käivitage kohalik taustsüsteem (vaikimisi kuulamine http://127.0.0.1:18762)
moon run --target native demo/native

# demo/native ja demo/cf ülekatva lõpust-lõpuni testi käivitamine
bun test ./demo/test.js
```
