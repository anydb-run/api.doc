Apple M2 Max (ARM64 / macOS) ਅਤੇ AMD Ryzen AI Max+ 395 (x86_64 / Linux) 'ਤੇ, Native ਅਤੇ Wasm-GC release ਟਾਰਗੇਟਾਂ ਹੇਠ `@buf.ByteBuf`, `@buf.ReadBuf` ਅਤੇ MoonBit ਦੀ ਅਧਿਕਾਰਤ ਮਿਆਰੀ ਲਾਇਬ੍ਰੇਰੀ `@buffer.Buffer` (`moonbitlang/core/buffer`) ਦੇ ਪੜ੍ਹਨ-ਲਿਖਣ ਅਤੇ ਐਨਕੈਪਸੂਲੇਸ਼ਨ ਥਰੂਪੁੱਟ ਦੀ ਤੁਲਨਾ ਕਰੋ:

![MoonBit buf ਅਤੇ ਮਿਆਰੀ ਲਾਇਬ੍ਰੇਰੀ buffer ਦੇ ਥਰੂਪੁੱਟ ਦੀ ਤੁਲਨਾ](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` ਅਤੇ `push_u64_le_4k`: ਲਗਾਤਾਰ ਲਿਟਲ-ਐਂਡੀਅਨ ਪੂਰਨ ਅੰਕ ਲਿਖਣ, ਇੱਕੋ ਐਰੇ ਦੇ ਵਿਸਤਾਰ ਰਣਨੀਤੀ ਅਤੇ ਇਨਲਾਈਨ ਬਾਈਟ ਪੈਕਿੰਗ ਦੇ ਲਿਖਣ-ਖਰਚੇ ਦੀ ਜਾਂਚ
- `push_bytes_64k` ਅਤੇ `frame_mux_4k`: ਵੱਡੇ ਸਲਾਈਸ਼ਾਂ ਦੀ ਵੱਧਾ ਜਾਂਚ, ਹੈੱਡਰ ਜੋੜਨ, ਪਲੇਸਹੋਲਡਰ ਬਣਾਉਣ ਅਤੇ ਮੂਲ ਸਥਾਨ ਉੱਤੇ ਵਾਪਸ ਭਰਨ ਵਾਲੇ `patch_uint32_le` ਦੇ ਮੁੜ-ਉਪਯੋਗ ਪਥਾਂ
- `push_utf8_4k`: ASCII ਫਾਸਟ ਪਾਥ ਰਾਹੀਂ ਕੋਡਿੰਗ ਬਾਈਟਾਂ ਨੂੰ ਸਿੱਧਾ ਬੈਚ ਕਾਪੀ ਕਰੋ, ਤਾਂ ਜੋ ਹਰ ਅੱਖਰ ਦੀ ਸਕੈਨਿੰਗ ਅਤੇ ਵਾਰ-ਵਾਰ ਵਿਸਤਾਰ ਤੋਂ ਬਚਿਆ ਜਾ ਸਕੇ
- `find_byte_4k` ਅਤੇ `find_crlf_4k`: `ReadBuf` SWAR ਵਰਡ-ਅੰਦਰ ਬਾਈਟ ਮਾਸਕ ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਵੱਖਕਰਨ ਚਿੰਨ੍ਹਾਂ ਦੀ ਸਮਾਂਤਰ ਖੋਜ ਕਰਦਾ ਹੈ, ਜਿਸ ਨਾਲ ਹਰ ਬਾਈਟ ਲਈ ਬ੍ਰਾਂਚ ਜਾਂਚ ਘਟਦੀ ਹੈ
