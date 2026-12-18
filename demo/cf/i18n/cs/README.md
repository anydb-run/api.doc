# demo/cf

Ukázka backendu pro spuštění binárního RPC a rozhraní pro ověřovací kódy na Cloudflare Workers Wasm-GC, založená na [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), která pomocí `cloudflare:sockets` prozkoumává uzly PostgreSQL a Valkey (bez hostování statických souborů).

Dynamické požadavky procházejí mostem se zpětným voláním (jiným než JSPI) do koutin MoonBit a zajišťují obchodní směrování i přepínání při selhání více uzlů shodné s nativním vstupem.

Pro společné ladění front-endu (např. `Captcha.hix`) spusťte v `~/rs/any/webc` příkaz `bun dev` a kombinujte ho s `bun demo/cf/dev.js`, která implicitně naslouchá na portu `18762`.

## Architektura a opětovné použití

- Knihovna pro přizpůsobení sond napříč cíli [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): obaluje analýzu `PG_URL` a `VK_URL` i logiku detekce více uzlů; sdílená tímto příkladem a [demo/native](https://github.com/anydb-run/api/tree/main/demo/native).
- Vstupní spojovací kód [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): při inicializaci modulu registruje `@cf_sock.init_cf_sockets()`, `@demo_db.register()` a továrnu na směrování a hostiteli exportuje `cf_on` a `http_start`.
- Vstupní bod mostu pro sokety [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): na základě čistého HTTP mostu připojuje `cloudflare:sockets`, přičemž [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) přímo přeposílá požadavky do vrstvy mostu
- Společné skripty a testovací pomocníky: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) zajišťuje kódování a dekódování binárních rámů i analýzu identifikátorů funkcí, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) sestavuje pracovní adresář `workerd` a [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) poskytuje místní simulační službu.

## Optimalizace výkonu a velikosti

- Inlinované instrukce SIMD128: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) pro cíle `wasm` a `wasm-gc` zapíná [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) a pomocí vektorových instrukcí `@simd` zrychluje vyhledávání bajtů v bufech.
- Jednotné předvolby optimalizace: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) a [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) spravují sadu funkcí podporovaných Cloudflare Workers; výchozí zapnutí zajišťují [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) a [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js).
- Kompromis mezi ořezáním pro vydání a laděním: sestavení Release aktivuje `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` a `--strip-*` pro odstranění laděcích segmentů; sestavení Debug používá `-O1 -g` a zachovává laděcí symboly; skript umožňuje přepsat úroveň optimalizace pomocí `--opt`.
- Optimalizace řetězců ve fázi propojování: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) zapíná `use-js-builtin-string` a `imported-string-constants` a spolu s `wasm_esm_integration_builtins` zmenšuje objem mostu pro řetězce.

## Vysvětlení konfigurace

- Název cílového Workeru: v místním `demo/cf/conf/cf/CF.js` exportujte `CF_NAME` nebo jej přepište environmentální proměnnou `CF_WORKER_NAME`; bez konfigurace se použije záložní [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js).
- Přihlašovací údaje k rozhraní: v `~/.config/token/cf.js` exportujte `CF_TOKEN` a `CF_ID`.
- Detekce databáze a mezipaměti: V souboru `demo/cf/conf/cf/env.js` nebo v proměnných prostředí nastavte `PG_URL` a `VK_URL`, více rovnocenných uzlů oddělte anglickým čárkou; [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) je rozpozná jako `secret_text` a nahraje je jako svázané hodnoty

```sh
# Příklad připojovacího řetězce pro více uzlů
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Spouštění a nasazení

```sh
# Spuštění end-to-end testů pokrývajících demo/native i demo/cf (ověření SIMD128, RPC, ověřovacích kódů a přepínání při selhání)
bun test ./demo/test.js

# Spuštění lokální vývojové služby workerd (implicitně naslouchá na http://127.0.0.1:18762)
bun demo/cf/dev.js

# Sestavte binárky s optimalizací na úrovních Debug i Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Zabalte optimalizované výstupy, nahrajte je do Cloudflare Workers a spusťte online ověření
bun demo/cf/dist.js
```
