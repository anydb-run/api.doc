# http/bench

HTTP ප්‍රොටෝකෝල මූලික සංරචක, මැදිස්ථාන පයිප්ලයින් සහ HTTP/1.1 පයිප්ලයින්කරණ සේවා සුෂ්ම පරීක්ෂණ කට්ටලය; ඉල්ලීම් හැඩ විශ්ලේෂණය, මාර්ගගත කිරීම සහ මතක පයිප්ලයින් සම්බන්ධතා සැකසීමට ගතවන කාලය මනිනු ලැබේ.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) සහ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) අඩංගු වන අතර, සැබෑ ලූප්-බැක් TCP සංසන්දනය [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) හි බලන්න.

## ක්‍රියාත්මක කිරීමේ ක්‍රමය

Native හෝ Wasm-GC යටතේ මතක මට්ටමේ HTTP සුෂ්ම පරීක්ෂණ ක්‍රියාත්මක කරන්න:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

එක් ක්ලික් එකකින් Native, Wasm-GC සුෂ්ම පරීක්ෂණ සහ ලූප්-බැක් TCP සංසන්දන පරීක්ෂණ ක්‍රියාත්මක කරන්න:

```bash
bun ./http/bench/script/run.js
```

## ඇගයීම් විෂයයන්

- `headers_get_set_64`: `Headers` හි අකුරු-විශේෂයෙන් අසංවේදී සෙවීම්, සැකසුම් සහ මකා ඉවත් කිරීම් ක්‍රියාකාරකම්
- `cookie_get_multi_64`: `@base.cookie_get` මඟින් බහු-තාන්තු-මූල්‍ය `Cookie` ඉල්ලීම් හැඩයකින් නිශ්චිත ක්ෂේත්‍ර ප්‍රථාරණය කිරීම
- `router_mw_put_16`: `Router` විසින් `Cors`, `RealIp` සහ `TraceLog` මැදිස්ථාන කඳුරක් හරහා සිදු කරන `PUT` මාර්ගගත කිරීම
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` මඟින් මතක පයිප්ලයින් මත සිදු කරන HTTP/1.1 පයිප්ලයින්කරණ `GET` සහ `PUT` ඉල්ලීම් සැකසීම
