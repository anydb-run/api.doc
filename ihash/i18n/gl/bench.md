Baseado en Apple M2 Max (ARM64 / ARMv8 Crypto) e AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), compárase a capacidade de transferencia de `@ihash`, Rust [ihash](https://github.com/u220/ihash) e a biblioteca estándar de MoonBit `@builtin.Hasher` con mensaxes de varios tamaños e recheo de fluxo de claves CTR:

![Comparación da capacidade de transferencia de ihash de MoonBit, ihash de Rust e a biblioteca estándar](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Intervalo de mensaxes curtas (de `hash_16b` a `hash_256b`): métrica principal da sobrecarga fixa da convención de chamadas, da preparación do marco de pila e do dobre AES nunha soa pasada
- Intervalo de mensaxes medianas e grandes (de `hash_1k` a `hash_1m`): o obxectivo Native usa un encadeamento paralelo de instrucións de hardware en múltiples canles para dobrar bloques de entrada, alcanzando o límite superior do ancho de banda de acceso á memoria e de descodificación
- `stream_1m`: avaliación da capacidade de transferencia de saída de `Stream::fill` ao xerar en lote o fluxo de claves AES-CTR mediante instrucións de hardware
- O obxectivo Wasm-GC executa unha implementación AES T-Table sen asignacións no montón, garantindo consistencia a nivel de bit coas implementacións de referencia Native e Rust
