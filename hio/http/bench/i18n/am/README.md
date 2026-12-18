# http/bench

የHTTP ፕሮቶኮል መሠረታዊ ክፍሎች፣ የመካከለኛ ሶፍትዌር ፓይፕላይን እና HTTP/1.1 የፒፕላይን ማገልገያ ማይክሮቤንችማርክ ስብስብ፤ የጥያቄ ራስ መተንተን፣ የመንገድ ስርጭት እና የሜሞሪ ፒፕ ድልድይ ማስኬያ ጊዜን ይለካል።

[http/base](https://github.com/anydb-run/api/tree/main/http/base)፣ [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)፣ [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) እና [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)ን ያካትታል፤ የእውነተኛ የዙር-ገቢ TCP ንጽጽር ለማየት [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) ይመልከቱ።

## አስኬያ ዘዴ

በNative ወይም በWasm-GC ሥር የሜሞሪ ደረጃ HTTP ማይክሮቤንችማርክን አስኬዱ፦

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native፣ Wasm-GC ማይክሮቤንችማርኮችን እና የዙር-ገቢ TCP ንጽጽር ሙከራን በአንድ ጠቅታ አስኬዱ፦

```bash
bun ./http/bench/script/run.js
```

## የግምገማ ፕሮጀክቶች

- `headers_get_set_64`፦ `Headers` የፊደል መጠንን ሳይመለከት መፈለግ፣ ማስገባት እና መሰረዝ
- `cookie_get_multi_64`፦ `@base.cookie_get` ከብዙ ቁልፍ-እሴት ያላቸው `Cookie` ራስ ጥያቄ ውስጥ የተወሰነ ሜዳን ይውስዳል
- `router_mw_put_16`፦ `Router` በ`Cors`፣ `RealIp` እና `TraceLog` መካከለኛ ሶፍትዌር ስብስብ ያልፎ የሚደረግ የ`PUT` መንገድ ስርጭት
- `h1_pipe_get_20` / `h1_pipe_put_10`፦ `@h1.serve_conn` በሜሞሪ ፒፕ ላይ የሚያስኬዳቸው HTTP/1.1 የፒፕላይን `GET` እና `PUT` ጥያቄዎች ማስኬያ
