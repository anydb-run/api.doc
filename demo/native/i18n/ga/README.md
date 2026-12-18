# demo/native

Pointe iontrála cúilíon HTTP dúchasach don sampla aipéid, a sholáthraíonn rútaí eangail RPC dé-éadroma, pointe cainte cód dearctha, agus tacaíocht paraiméad oibriúcháin don phróiseas dúchasach (gan achainn chomhaid statacha).

Ar thosaíocht an tsheirbhise, glaoitear ar [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) chun crochtaí léirsí a chlárú, ag rith loighic léirsí faillbhrise PostgreSQL agus Valkey atá comhsheasmhach le [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) sa timpeallacht dhúchasach.

I gcás comhtháthaithe ar thaobh an chinn (mar shampla `Captcha.hix`), rith `bun dev` i `~/rs/any/webc` i gcomhghaí le seirbhís an chúilíon seo, ar a bhfuil éisteacht ar bhealach réamhshocaithe ar phort `18762`.

## Roinn choigeartaithe

Rialaítear seoladh éisteachta agus sprioc nasc an chúilíon trí athocruithe comhshuaigh：

- `HOST` agus `PORT`：príomhaí agus port éisteachta, réamhshocaithe go `127.0.0.1` agus `18762`

- `PG_URL` agus `VK_URL`: sreanga nasc PostgreSQL / Valkey roghnacha, ag tacú le hainmneacha ilnód arna scaradh le comharthaí

- `REUSE_PORT` agus `PIN_CPU`: rogha úsáide arís port agus uimhir croí CPU

- `CTRL_UDS` agus `READY_FILE`: bealach an tsocaid rialaithe agus comhad fógra réidh, le scripteanna tástála fanacht go comhuaineach go dtí go mbíonn an tseirbhís ar siúl

## Tógáil agus tástáil

```sh
# Compaigh agus tosú an chúilíon dúchasach (éisteacht réamhshocaithe ar http://127.0.0.1:18762)
moon run --target native demo/native

# Rith an tástáil ó dheireadh go deireadh a chlúdaíonn demo/native agus demo/cf
bun test ./demo/test.js
```
