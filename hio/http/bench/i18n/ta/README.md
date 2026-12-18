# http/bench

HTTP நெறிமுறையின் அடிப்படைக் கூறுகள், மிடில்வேர் பைப்லைன்கள் மற்றும் HTTP/1.1 பைப்லைனிங் சேவை மைக்ரோபெஞ்ச்மார்க் தொகுப்பு; கோரிக்கைத் தலைப்புகளைப் பகுப்பாய்வு செய்தல், வழிநடத்தி விநியோகித்தல் மற்றும் நினைவகப் பைப்லைன் இணைப்புகளைக் கையாளுதல் ஆகியவற்றுக்கான நேரச் செலவுகளை அளவிடுகிறது.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) மற்றும் [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ஆகியவற்றை உள்ளடக்குகிறது; உண்மையான லூப்ப்பேக் TCP ஒப்பீடு [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) இல் காணலாம்.

## இயக்க முறை

Native அல்லது Wasm-GC சூழலில் நினைவக அளவிலான HTTP மைக்ரோபெஞ்ச்மார்க்கை இயக்கவும்:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC மைக்ரோபெஞ்ச்மார்க்குகள் மற்றும் லூப்ப்பேக் TCP ஒப்பீட்டுச் சோதனைகளை ஒரே கிளிக்கில் இயக்கவும்:

```bash
bun ./http/bench/script/run.js
```

## மதிப்பீட்டுப் பிரிவுகள்

- `headers_get_set_64`: `Headers`-இல் பெரிய/சிறிய எழுத்து வேறுபாட்டைப் பொருட்படுத்தாத விதத்தில் தேடல், அமைத்தல் மற்றும் நீக்குதல் செயல்பாடுகள்
- `cookie_get_multi_64`: பல சாவி-மதிப்பு ஜோடிகளைக் கொண்ட `Cookie` கோரிக்கைத் தலைப்பிலிருந்து குறிப்பிட்ட புலத்தைப் பிரித்தெடுக்க `@base.cookie_get` பயன்படுத்துதல்
- `router_mw_put_16`: `Cors`, `RealIp` மற்றும் `TraceLog` மிடில்வேர் தொகுப்பின் வழியாக `Router`-இல் `PUT` வழிநடத்தி விநியோகம்
- `h1_pipe_get_20` / `h1_pipe_put_10`: நினைவகப் பைப்லைனில் `@h1.serve_conn` மூலம் HTTP/1.1 பைப்லைனிங் `GET` மற்றும் `PUT` கோரிக்கைகளைக் கையாளுதல்
