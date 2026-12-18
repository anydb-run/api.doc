# http/bench

HTTP хаттамасының негізгі құрамдас бөліктері, орта бағдарламалық құралдар құбыры және HTTP/1.1 конвейерлі қызмет микробенчмарк жиынтығы; сұрау басын талдау, жолдарды тарату және жады құбыры арқылы қосылыстарды өңдеу уақытын өлшейді.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) және [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) бағыттарын қамтиды; нақты ішкі қосылыстағы TCP салыстыруына [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) бағытынан қараңыз.

## Іске қосу тәсілі

Native немесе Wasm-GC ортасында жады деңгейіндегі HTTP микробенчмаркін іске қосыңыз:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native және Wasm-GC микробенчмарктері мен ішкі қосылыстағы TCP салыстырмалы сынағын бір батырмамен іске қосыңыз:

```bash
bun ./http/bench/script/run.js
```

## Бағалау элементтері

- `headers_get_set_64`：`Headers` деректеріне регистрге тәуелсіз іздеу, мәнді орнату және жою операциялары
- `cookie_get_multi_64`：`@base.cookie_get` арқылы бірнеше кілт-мән жұбынан тұратын `Cookie` сұрау басынан белгіленген өрісті алу
- `router_mw_put_16`：`Router` арқылы `Cors`, `RealIp` және `TraceLog` орта бағдарламалық құралдарының стегінен өтетін `PUT` жолдауын тарату
- `h1_pipe_get_20` / `h1_pipe_put_10`：`@h1.serve_conn` арқылы жады құбырындағы HTTP/1.1 конвейерлеуінің `GET` және `PUT` сұрауларын өңдеу
