# demo/native

Prìomh phuing inntrigidh a' chùlaibh HTTP thùsail airson an aplacaid eisimpleir, a' toirt seachad rianachd eadar-aghaidh RPC binèir, crìochan còd dearbhaidh, agus taic airson paramadairean cumail suas phròiseasan tùsail (gun fhaidhlichean stèidhichte a chumail).

Nuair a thèid an t-seirbheis a chur air bhog, thèid [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) a ghairm gus crùbagan sgrùdaidh a chlàradh, agus mar sin ruithidh e san àrainneachd thùsail an aon loidsig sgrùdaidh gluasad-fàilligeadh airson PostgreSQL agus Valkey ri [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Airson co-riaghladh an t-siostaim aghaidh (leithid `Captcha.hix`), ruith `bun dev` ann an `~/rs/any/webc`, ag obair còmhla ris an t-seirbheis chùlaibh a tha ag èisteachd gu h-àbhaisteach air port `18762`.

## Roghainnean rèiteachaidh

Smachd air seòladh èisteachd agus prìomh-ìre ceangail an t-siostaim air cùlaibh tro chaochladairean àrainneachd:

- `HOST` agus `PORT`: am prìomh-ìre agus am port air a bheil an t-seirbheis ag èisteachd, gu h-àbhaisteach `127.0.0.1` agus `18762`

- `PG_URL` agus `VK_URL`: sreathan ceangail roghnach airson PostgreSQL / Valkey, a’ toirt taic do iomadh seòladh nòd co-ionann air an sgaradh le cromagan

- `REUSE_PORT` agus `PIN_CPU`: suidse ath-chleachdaidh port agus àireamh a’ chridhe CPU air a bheil e ceangailte

- `CTRL_UDS` agus `READY_FILE`: slighe an t-sòcaid smachd agus sgrìobhainn fiosrachaidh port deiseil, airson sgrìobhainnean-deuchainn feitheamh gu co-òrdanaichte gus am bi an t-seirbheis air a bhrosnachadh

## Togail agus deuchainn

```sh
# Cuir an t-siostam tùsail air cùlaibh ri chèile agus tòisich e (ag èisteachd gu h-àbhaisteach air http://127.0.0.1:18762)
moon run --target native demo/native

# Ruitheadh deuchainnean ceann-ri-ceann a dh’fhaodas demo/native agus demo/cf a chòmhdach
bun test ./demo/test.js
```
