Com base no Apple M2 Max (ARM64 / macOS) e no AMD Ryzen AI Max+ 395 (x86_64 / Linux), comparação do throughput de leitura/escrita e encapsulamento de `@buf.ByteBuf`, `@buf.ReadBuf` e da biblioteca padrão oficial do MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) sob os alvos Native e Wasm-GC release:

![Comparação de throughput entre o buf do MoonBit e o buffer da biblioteca padrão](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` e `push_u64_le_4k`: gravação contínua de inteiros little-endian, verificando a estratégia de expansão de um único array e o overhead de gravação do empacotamento inline de bytes
- `push_bytes_64k` e `frame_mux_4k`: cobertura de acréscimo de grandes fatias, bem como do caminho de reutilização de concatenação de cabeçalho, preenchimento e reescrita in-place com `patch_uint32_le`
- `push_utf8_4k`: canal rápido para ASCII que copia em lote diretamente os bytes codificados, evitando varredura caractere a caractere e expansões repetidas
- `find_byte_4k` e `find_crlf_4k`: o `ReadBuf` emprega máscaras de bytes SWAR dentro da palavra para detectar delimitadores em paralelo, reduzindo verificações de ramificação byte a byte
