# http/bench

HTTP ପ୍ରୋଟୋକଲର ମୌଳିକ ଉପାଦାନ, ମିଡଲୱେୟାର ପାଇପଲାଇନ୍ ଏବଂ HTTP/1.1 ପାଇପଲାଇନ୍ଡ ସେଭିସ ମାଇକ୍ରୋବେଞ୍ଚମାର୍କ ସୁଟ୍, ଯାହା ରିକ୍ୱେଷ୍ଟ ହେଡର୍ ପାର୍ସିଂ, ରାଉଟିଂ ଡିଷ୍ଟ୍ରିବ୍ୟୁସନ ଏବଂ ମେମୋରି ପାଇପ୍ କନେକ୍ସନ୍ ହ୍ୟାଣ୍ଡଲିଂରେ ଲାଗୁଥିବା ସମୟ ମାପେ।

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ଏବଂ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)କୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ; ବାସ୍ତବ ଲୁପ୍‌ବ୍ୟାକ୍ TCP ତୁଳନା ପାଇଁ [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) ଦେଖନ୍ତୁ।

## ଚାଲାଇବା ପଦ୍ଧତି

Native କିମ୍ବା Wasm-GC ଅଧୀନରେ ମେମୋରି-ସ୍ତରୀୟ HTTP ମାଇକ୍ରୋବେଞ୍ଚମାର୍କ ଚାଲାନ୍ତୁ:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

ଏକ କ୍ଲିକରେ Native, Wasm-GC ମାଇକ୍ରୋବେଞ୍ଚମାର୍କ ଏବଂ ଲୁପ୍‌ବ୍ୟାକ୍ TCP ତୁଳନାତ୍ମକ ପରୀକ୍ଷଣ ଚାଲାନ୍ତୁ:

```bash
bun ./http/bench/script/run.js
```

## ମୂଲ୍ୟାୟନ ପ୍ରକଳ୍ପ

- `headers_get_set_64`: `Headers` ର କେସ୍-ଅସମ୍ବେଦନଶୀଳ କ୍ୱେରି, ସେଟ୍ ଏବଂ ଡିଲିଟ୍ ଅପରେସନ୍
- `cookie_get_multi_64`: `@base.cookie_get` ଦ୍ୱାରା ବହୁ କୀ-ମୂଲ୍ୟ ଯୁଗଳଯୁକ୍ତ `Cookie` ରିକ୍ୱେଷ୍ଟ ହେଡର୍‌ରୁ ନିର୍ଦ୍ଦିଷ୍ଟ ଫିଲ୍ଡ ବାହାର କରିବା
- `router_mw_put_16`: `Cors`, `RealIp` ଏବଂ `TraceLog` ମିଡଲୱେୟାର ଷ୍ଟାକ୍ ଦେଇ `Router` ର `PUT` ରାଉଟିଂ ଡିଷ୍ଟ୍ରିବ୍ୟୁସନ
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` ଦ୍ୱାରା ମେମୋରି ପାଇପ୍‌ରେ HTTP/1.1 ପାଇପଲାଇନ୍ଡ `GET` ଏବଂ `PUT` ରିକ୍ୱେଷ୍ଟ ପ୍ରକ୍ରିୟାକରଣ
