# demo/cf

Намунаи бэкенд барои иҷрои RPC-и бинарӣ ва интерфейси CAPTCHA дар Cloudflare Workers Wasm-GC дар асоси [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), ки тавассути `cloudflare:sockets` гиреҳаҳои PostgreSQL ва Valkey-ро тафтиш мекунад (файлҳои статикӣ мизбонӣ намешаванд).

Дархостҳои динамикӣ тавассути пули callback-и ғайри JSPI ба корутинҳои MoonBit ворид шуда, маршрутизатсияи тиҷории мувофиқи нуқтаи вуруди native ва гузариш байни чанд гиреҳ ҳангоми хатогиро амалӣ месозанд.

Барои санҷиши муштараки фронтенд (масалан, `Captcha.hix`), дар `~/rs/any/webc` фармони `bun dev`-ро иҷро кунед ва онро ҳамроҳ бо `bun demo/cf/dev.js`, ки ба таври пешфарз ба порти `18762` гӯш мекунад, истифода баред.

## Меъморӣ ва истифодаи такрорӣ

- Китоби мутобиқсозии санҷишҳои бисёрмақсадӣ [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): таҳлили `PG_URL` ва `VK_URL`-ро ҳамчунин мантиқи санҷиши бисёргиреҳиро мепечонад ва барои истифодаи якҷояи ин намуна ва [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) пешниҳод мешавад
- Маводи пайвасткунандаи даромадгоҳ [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): ҳангоми ибтидои модул `@cf_sock.init_cf_sockets()`, `@demo_db.register()` ва корхонаи роҳгузариро сабт мекунад ва `cf_on` ва `http_start`-ро ба мизбон содир мекунад
- Нуқтаи вуруди пули сокет [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): дар асоси пули танҳо HTTP, `cloudflare:sockets` васл карда мешавад ва [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) дархостҳоро мустақиман ба қабати пул интиқол медиҳад
- Скриптҳои умумӣ ва ёрирасони санҷиш: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) барои рамзгузорӣ ва рамзкушоии кадрҳои байналӣ ва таҳлили шиносаи функсияҳо масъул аст; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) директорияи иҷрои `workerd`-ро ташкил мекунад; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) хидматҳои маҳаллии тақлидиро пешниҳод мекунад

## Беҳбуди суръат ва ҳаҷм

- Фармонҳои SIMD128-и ҳамроҳшуда: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) дар ҳадафҳои `wasm` ва `wasm-gc` [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm)-ро фаъол карда, бо истифода аз фармонҳои вектории `@simd` ҷустуҷӯи байтҳои буферро суръат мебахшад
- Танзимоти ягонаи беҳбудисозӣ: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ва [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) маҷмӯи хусусиятҳои дастгиришавандаи Cloudflare Workers-ро нигоҳ медоранд ва [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ва [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) онҳоро ба таври пешфарз фаъол мекунанд
- Мувозинати буриши нашр ва тасҳеҳ: сохтани Release `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ва `--strip-*`-ро фаъол карда, бахшҳои тасҳеҳиро хориҷ мекунад; сохтани Debug бо `-O1 -g` рамзҳои тасҳеҳиро нигоҳ медорад ва скриптҳо имкони иваз кардани сатҳи беҳбудисозӣ бо `--opt`-ро фароҳам меоранд
- Беҳбуди сатрҳо дар давраи пайвасткунӣ: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` ва `imported-string-constants`-ро фаъол карда, ҳамроҳи `wasm_esm_integration_builtins` ҳаҷми пули сатрҳоро коҳиш медиҳад

## Шарҳи танзимот

- Номи Worker-и ҳадаф: дар `demo/cf/conf/cf/CF.js`-и маҳаллӣ `CF_NAME`-ро содир кунед ё онро тавассути тағйирёбандаи муҳитии `CF_WORKER_NAME` иваз намоед; агар танзим нашуда бошад, ба [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) бармегардад
- Маълумоти мушаххаси интерфейс: дар `~/.config/token/cf.js` `CF_TOKEN` ва `CF_ID`-ро содир кунед
- Санҷиши пойгоҳи додаҳо ва кэш: дар `demo/cf/conf/cf/env.js` ё тавассути тағйирёбандаҳои муҳитӣ `PG_URL` ва `VK_URL`-ро муайян кунед; барои чанд гиреҳи муқобил аз вергули англисӣ истифода баред, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) онҳоро ҳамчун `secret_text` шинохта, боргузорӣ ва пайваст мекунад

```sh
# Мисоли занҷири пайвастшавии бисёргиреҳӣ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Иҷро ва ҷойгиркунӣ

```sh
# Санҷишҳои аз оғоз то анҷомро иҷро кунед, ки demo/native ва demo/cf-ро фаро мегиранд (SIMD128, RPC, CAPTCHA ва гузариш ба захиравӣ ҳангоми хатогӣ санҷида мешаванд)
bun test ./demo/test.js

# Хидмати локалии таҳиявии workerd-ро оғоз кунед (ба таври пешфарз ба http://127.0.0.1:18762 гӯш мекунад)
bun demo/cf/dev.js

# Маҳсулотро бо сатҳҳои оптимизатсияи Debug ва Release алоҳида компилатсия кунед
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Бастабандӣ ва оптимизатсия, боргузорӣ ва ҷойгиркунӣ ба Cloudflare Workers ва иҷрои санҷиши онлайнӣ
bun demo/cf/dist.js
```
