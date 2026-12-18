# http/bench/tcp

Bun-tomhas coimeas toraidh frithealaichean TCP cearcallach HTTP/1.1 – fo dheuchainn bhrùthaidh cho-shìnte air an t-seirbheis chearcallach aig an inneal aig an taigh, tha e a' dèanamh coimeas eadar an [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) a chaidh a leasachadh sa dhachaigh agus an seirbheis oifigeil `moonbitlang/core/async/http`

Faic [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) airson bun-tomhasan beaga aig ìre na cuimhne。

## Dòigh obrachaidh

Chan eil am bun-tomhas seo a' cur taic ris ach do chin-uidhe Native; faodar a ruith gu dìreach no tro sgriobt cruinneachaidh gus coimeas toraidh a thoirt a-mach：

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Pròiseactan an deuchainn

- `tcp_get_c1_300`：iarrtasan leantainneach `GET /health` tro aon cheangal maireannach
- `tcp_get_c16_1600`：iarrtasan `GET /health` tro iomadh ceangal maireannach a' ruith aig an aon àm
- `tcp_put128_c16_1600`：iarrtasan `PUT /echo` ath-fhulang le luchd 128 bait tro iomadh ceangal maireannach a' ruith aig an aon àm
