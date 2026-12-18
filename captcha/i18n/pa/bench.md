Apple M2 Max（ARM64） ਅਤੇ AMD Ryzen AI Max+ 395（x86_64） ਦੇ ਆਧਾਰ 'ਤੇ, ਡਿਫਾਲਟ ਕੈਨਵਸ ਆਕਾਰ ਵਿੱਚ `@captcha`（Native C/SIMD ਅਤੇ Wasm-GC） ਅਤੇ Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) ਦੀ ਜਨਰੇਸ਼ਨ, ਰੈਂਡਰਿੰਗ ਅਤੇ ਵੈਰੀਫਿਕੇਸ਼ਨ ਥ੍ਰੁਪੁੱਟ ਦੀ ਤੁਲਨਾ:

![MoonBit captcha ਅਤੇ Rust captcha_verify ਦੇ ਥ੍ਰੁਪੁੱਟ ਦੀ ਤੁਲਨਾ](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- ਪੂਰੀ ਜਨਰੇਸ਼ਨ ਪ੍ਰਕਿਰਿਆ ਵਿੱਚ ਕਣ ਰੈਂਡਰਿੰਗ ਅਤੇ ਡਾਇਨਾਮਿਕ WebP ਐਨਕੋਡਿੰਗ ਸਮੇਂ ਨੂੰ ਵੱਖਰੇ ਤੌਰ 'ਤੇ ਗਿਣਿਆ ਜਾਂਦਾ ਹੈ; Native ਬੈਕਐਂਡ ਵਿੱਚ ਸਟ੍ਰਕਚਰ-ਐਰੇ ਕਣ-ਫੇਜ਼, NEON / AVX2 ਐਂਬੀਐਂਟ ਆਕਲੂਜ਼ਨ ਡਰਾਇੰਗ ਅਤੇ ਬ੍ਰਾਂਚ-ਲੈਜ਼ ਬ੍ਰਾਈਟ-ਸਪੋਟ ਬਲੰਡਿੰਗ ਸਿਰਜਿਆ ਜਾਂਦਾ ਹੈ
- ਸੁਝਾਅ ਕੋਆਰਡੀਨੇਟ ਡੈਰੀਵੇਸ਼ਨ（`targets`） ਅਤੇ ਕਲਿੱਕ ਵੈਰੀਫਿਕੇਸ਼ਨ（`verify`） ਵਿੱਚ ਸਿਰਫ਼ BLAKE3 ਅਤੇ WyRand ਸਟੇਟ ਕੰਪਿਊਟੇਸ਼ਨ ਸ਼ਾਮਲ ਹੈ; ਪਿਕਸਲ ਬਫ਼ਰ ਨੂੰ ਐਨਕੋਡ ਜਾਂ ਡੀਕੋਡ ਕਰਨ ਦੀ ਲੋੜ ਨਹੀਂ
- Wasm-GC ਅਤੇ Native ਦੋਵੇਂ ਇੱਕੋ ਕੌਂਫਿਗਰੇਸ਼ਨ, ਸਾਲਟ ਅਤੇ ਸੀਡ ਹੇਠ ਹਰੇਕ ਕੋਆਰਡੀਨੇਟ 'ਤੇ ਬਿਲਕੁਲ ਇੱਕੋ ਹਿੱਟ ਸਥਾਨ ਪੈਦਾ ਕਰਦੇ ਹਨ
