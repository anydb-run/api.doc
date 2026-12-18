Com base no Apple M2 Max (ARM64 / ARMv8 Crypto) e no AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), comparação do rendimento do `@ihash`, do Rust [ihash](https://github.com/u220/ihash) e do `@builtin.Hasher` da biblioteca padrão do MoonBit com mensagens de múltiplos tamanhos e preenchimento de fluxo de chave CTR：

![Comparação de rendimento entre o ihash do MoonBit, o ihash do Rust e a biblioteca padrão](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Intervalo de mensagens curtas (de `hash_16b` a `hash_256b`): foco na medição da sobrecarga fixa da convenção de chamada, da preparação do frame de pilha e da dobragem AES em uma única rodada
- Intervalo de mensagens médias e grandes (de `hash_1k` a `hash_1m`): o alvo Native utiliza um pipeline paralelo de instruções de hardware multicanal para dobrar blocos de entrada, aproveitando ao máximo a largura de banda de acesso à memória e de decodificação
- `stream_1m`: avalia o rendimento de saída do `Stream::fill` na geração em lote do fluxo de chave AES-CTR por meio de instruções de hardware
- O alvo Wasm-GC executa a implementação T-Table AES sem alocação de heap, garantindo consistência bit a bit com as implementações de referência Native e Rust
