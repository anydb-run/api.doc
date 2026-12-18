# demo/native

Mynediad cefndir hanfodol HTTP yr ap enghraifft, sy'n darparu llywio rhyngwyneb RPC deuaidd, pwyntiau derbyn cod cadarnhau, a chefnogaeth paramedrau gweithredu a chynnal prosesau hanfodol (heb gynnal ffeiliau sefydlog).

Wrth gychwyn, mae'r gwasanaeth yn galw [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) i gofnodi crochen canfod, gan roi'r logeg canfod trosglwyddo methiant PostgreSQL a Valkey sy'n gyson â [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) i weithredu yn yr amgylchedd brodorol.

Ar gyfer cyd-drochi'r blaen (e.e. `Captcha.hix`), rhedwch `bun dev` yn `~/rs/any/webc` a'i ddefnyddio gyda'r gwasanaeth cefndir lleol sy'n gwrando'n ddiofyn ar borth `18762`.

## Eitemau cyfluniad

Rheolwch yr uned gwrando a tharged cysylltiad y cefndir trwy amgylcheddau:

- `HOST` a `PORT`: y gwesteiwr a'r porth gwrando, yn ddiofyn `127.0.0.1` a `18762`

- `PG_URL` a `VK_URL`: llythrennau cysylltu PostgreSQL / Valkey ddewisol, sy'n cefnogi rhannu sawl cyfeiriad nod cyfartal â chomyddau

- `REUSE_PORT` a `PIN_CPU`: switsch aildefnyddio porth a rhif craidd CPU i'w gysylltu

- `CTRL_UDS` a `READY_FILE`: llwybr y sòcod rheoli a'r ffeil hysbysiad porth barod, a ddefnyddir gan sgriptiau profi i aros yn gydamserol nes i'r gwasanaeth gychwyn

## Adeiladu a phrofi

```sh
# Cyflwyno a chychwyn y cefndir hanfodol (yn gwrando'n ddiofyn ar http://127.0.0.1:18762)
moon run --target native demo/native

# Rhedeg profion pen i ben sy'n cwmpasu demo/native a demo/cf
bun test ./demo/test.js
```
