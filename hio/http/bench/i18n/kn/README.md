# http/bench

HTTP ಪ್ರೋಟೋಕಾಲ್‌ನ ಮೂಲ ಘಟಕಗಳು, ಮಧ್ಯವರ್ತಿ ಪೈಪ್‌ಲೈನ್ ಮತ್ತು HTTP/1.1 ಪೈಪ್‌ಲೈನ್‌ಡ್ ಸರ್ವಿಸ್ ಮೈಕ್ರೋಬೆಂಚ್‌ಮಾರ್ಕ್ ಸೂಟ್, ಅನುರೋಧ ಹೆಡರ್ ಪಾರ್ಸಿಂಗ್, ರೂಟಿಂಗ್ ಡಿಸ್ಟ್ರಿಬ್ಯೂಷನ್ ಮತ್ತು ಮೆಮೊರಿ ಪೈಪ್ ಕನೆಕ್ಷನ್ ಪ್ರೊಸೆಸಿಂಗ್ ಕಾಲಾವಧಿಯನ್ನು ಅಳೆಯುತ್ತದೆ.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ಮತ್ತು [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ಅನ್ನು ಒಳಗೊಂಡಿದೆ; ವಾಸ್ತವಿಕ ಲೂಪ್‌ಬ್ಯಾಕ್ TCP ಹೋಲಿಕೆಗಾಗಿ [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) ನೋಡಿ.

## ನಡೆಸುವ ವಿಧಾನ

Native ಅಥವಾ Wasm-GC ಅಡಿಯಲ್ಲಿ ಮೆಮೊರಿ-ಸ್ತರದ HTTP ಮೈಕ್ರೋಬೆಂಚ್‌ಮಾರ್ಕ್‌ಗಳನ್ನು ನಡೆಸಿ:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

ಒಂದೇ ಕ್ಲಿಕ್‌ನಲ್ಲಿ Native, Wasm-GC ಮೈಕ್ರೋಬೆಂಚ್‌ಮಾರ್ಕ್‌ಗಳು ಮತ್ತು ಲೂಪ್‌ಬ್ಯಾಕ್ TCP ಹೋಲಿಕೆ ಪರೀಕ್ಷೆಗಳನ್ನು ನಡೆಸಿ:

```bash
bun ./http/bench/script/run.js
```

## ಮೌಲ್ಯಮಾಪನ ಐಟಂಗಳು

- `headers_get_set_64`: `Headers` ಅನ್ನು ಕೇಸ್-ಅಸೆನ್ಸಿಟಿವ್ ಆಗಿ ಕ್ವೇರಿ ಮಾಡುವ, ಸೆಟ್ ಮಾಡುವ ಮತ್ತು ಅಳಿಸುವ ಕಾರ್ಯಾಚರಣೆಗಳು
- `cookie_get_multi_64`: `@base.cookie_get` ಬಳಸಿ ಮಲ್ಟಿ-ಕೀ-ವ್ಯಾಲ್ಯೂ `Cookie` ಅನುರೋಧ ಹೆಡರ್‌ನಿಂದ ನಿರ್ದಿಷ್ಟ ಫೀಲ್ಡ್‌ಗಳನ್ನು ಹೊರತೆಗೆಯುವುದು
- `router_mw_put_16`: `Cors`, `RealIp` ಮತ್ತು `TraceLog` ಮಧ್ಯವರ್ತಿ ಸ್ಟ್ಯಾಕ್‌ಗಳ ಮೂಲಕ ಹಾದುಹೋಗುವ `Router` ನ `PUT` ರೂಟಿಂಗ್ ವಿತರಣೆ
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` ಮೆಮೊರಿ ಪೈಪ್‌ನಲ್ಲಿ HTTP/1.1 ಪೈಪ್‌ಲೈನ್‌ಡ್ `GET` ಮತ್ತು `PUT` ಅನುರೋಧಗಳನ್ನು ಸಂಸ್ಕರಿಸುವುದು
