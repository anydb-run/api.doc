# http/bench

HTTP ప్రోటోకాల్ ప్రాథమిక భాగాలు, మిడిల్‌వేర్ పైప్‌లైన్‌లు మరియు HTTP/1.1 పైప్‌లైనింగ్ సర్వీస్ మైక్రోబెంచ్మార్క్ సెట్, రిక్వెస్ట్ హెడర్ పార్సింగ్, రూట్ విడుదల మరియు మెమరీ పైప్ కనెక్షన్ ప్రాసెసింగ్ సమయాన్ని కొలుస్తుంది.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) మరియు [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) లను కవర్ చేస్తుంది; వాస్తవ లూప్‌బ్యాక్ TCP పోలికకు [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) చూడండి.

## నడపడం

Native లేదా Wasm-GC వద్ద మెమరీ-లెవెల్ HTTP మైక్రోబెంచ్‌మార్క్‌ను నడపండి:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC మైక్రోబెంచ్‌మార్క్‌లు మరియు లూప్‌బ్యాక్ TCP పోలిక పరీక్షలను ఒక్క క్లిక్‌తో నడపండి:

```bash
bun ./http/bench/script/run.js
```

## మూల్యాంకన ప్రాజెక్టులు

- `headers_get_set_64`: `Headers`లో కేస్-అన్సెన్సిటివ్ విచారణ, సెట్టింగ్ మరియు డిలీట్ ఆపరేషన్లు
- `cookie_get_multi_64`: `@base.cookie_get` ద్వారా బహుళ కీ-వాల్యూ జతలు ఉన్న `Cookie` రిక్వెస్ట్ హెడర్ నుంచి నిర్దిష్ట ఫీల్డ్‌ను సంగ్రహించడం
- `router_mw_put_16`: `Cors`, `RealIp` మరియు `TraceLog` మిడిల్‌వేర్ స్టాక్ ద్వారా వెళ్లే `Router` యొక్క `PUT` రూటింగ్ విడుదల
- `h1_pipe_get_20` / `h1_pipe_put_10`: మెమరీ పైప్‌పై `@h1.serve_conn` ద్వారా HTTP/1.1 పైప్‌లైన్‌డ్ `GET` మరియు `PUT` రిక్వెస్ట్ ప్రాసెసింగ్
