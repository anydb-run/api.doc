Basado en Apple M2 Max (ARM64 / ARMv8 Crypto) y AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), se compara el rendimiento de `@ihash`, Rust [ihash](https://github.com/u220/ihash) y `@builtin.Hasher` de la biblioteca estándar de MoonBit con mensajes de distintos tamaños y relleno de flujo de clave CTR:

![Comparación del rendimiento de ihash de MoonBit, ihash de Rust y la biblioteca estándar](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Intervalo de mensajes cortos (de `hash_16b` a `hash_256b`): se centra en medir la sobrecarga fija de la convención de llamada, la preparación del marco de pila y una única ronda de plegado AES
- Intervalo de mensajes medianos y grandes (de `hash_1k` a `hash_1m`): el objetivo Native aprovecha el paralelismo mediante el pipeline de instrucciones de hardware multicanal para plegar bloques de entrada, alcanzando el límite superior del ancho de banda de acceso a memoria y decodificación
- `stream_1m`: evalúa el rendimiento de salida de `Stream::fill` al generar en lote el flujo de clave AES-CTR mediante instrucciones de hardware
- El objetivo Wasm-GC ejecuta una implementación T-Table AES sin asignaciones en el heap, garantizando consistencia a nivel de bit con las implementaciones de referencia Native y Rust
