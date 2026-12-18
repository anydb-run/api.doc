# demo/native

Enirejo de la natura HTTP-fonaĵo de la ekzempla aplikaĵo, provizante rutaĵaron por binaraj RPC-interfacoj, kapĉan finpunkton kaj subtenon por parametroj de natursistema proceza administrado (ne gastigas statikajn dosierojn).

Dum startigo la servo alvokas [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) por registri sondajn hokojn, tiel ke en la natura medio ĝi rulu sondan logikon por fiasko-ŝaltilo de PostgreSQL kaj Valkey, kongruan kun [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Por kunlabora antaŭa-flanka testado (ekz. `Captcha.hix`), rulu `bun dev` en `~/rs/any/webc` kaj uzu ĝin kune kun la fonaĵa servo, kiu defaŭlte aŭskultas ĉe la haveno `18762`.

## Agordoj

Regu la aŭskultan adreson kaj la celon de la fonaĵa konekto per ĉirkaŭvariabloj:

- `HOST` kaj `PORT`: aŭskulta maŝino kaj haveno, defaŭlte `127.0.0.1` kaj `18762`

- `PG_URL` kaj `VK_URL`：opcionaj konektaj katenaroj por PostgreSQL / Valkey; subtenas plurajn egalrajtajn nodoj apartigitajn per komoj

- `REUSE_PORT` kaj `PIN_CPU`：ŝaltilo por havena repelto kaj la numero de CPU-kerno por ligado

- `CTRL_UDS` kaj `READY_FILE`：la vojo de la kontrola soketo kaj la dosiero pri preta haveno, por ke testskriptoj samtempige atendu la starton de la servo

## Konstruado kaj testado

```sh
# Kompilu kaj lanĉu la naturnan fonaĵon (defaŭlte aŭskultas ĉe http://127.0.0.1:18762)
moon run --target native demo/native

# Ruli de-ekstremitato-al-ekstremitato testojn, kiuj kovras demo/native kaj demo/cf
bun test ./demo/test.js
```
