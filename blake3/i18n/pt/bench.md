Com base no Apple M2 Max (ARM64 / ARMv8 NEON) e no AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), compare o throughput do `@blake3` com o `blake3` oficial em Rust e o [b3_tree](https://github.com/u220/b3_tree) em entradas contínuas, subárvores em blocos (`hash_blocks`) e fusão de nós pai (`merge_root`):

![Comparação de throughput entre MoonBit blake3, Rust blake3 e b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Mensagens curtas (de `hash_64b` a `hash_1k`): o caminho de registradores escalares em bloco único comprime diretamente, evitando latências de agendamento e carregamento SIMD
- Múltiplos blocos e mensagens grandes (de `hash_16k` a `hash_4m`): o alvo nativo distribui em tempo de execução, conforme as características do processador, os kernels de compressão paralela de múltiplos blocos para ARMv8 NEON ou x86 AVX2 / AVX-512
- `hash_blocks_4m` e `merge_root`: avaliam o throughput ao dividir subárvores de Merkle em tamanhos fixos e acumular incrementalmente o resumo da raiz, mantendo a saída idêntica byte a byte à especificação do `b3_tree`
- O alvo Wasm-GC executa o caminho de registradores escalares, equilibrando portabilidade multiplataforma e consistência de saída
