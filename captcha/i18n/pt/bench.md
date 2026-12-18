Com base no Apple M2 Max (ARM64) e no AMD Ryzen AI Max+ 395 (x86_64), compare, na dimensão padrão de tela, o throughput de geração, renderização e verificação do `@captcha` (C nativo/SIMD e Wasm-GC) e do Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Comparação de throughput entre o captcha do MoonBit e o captcha_verify do Rust](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- No fluxo completo de geração, o tempo de renderização de partículas e o tempo de codificação dinâmica de WebP são medidos separadamente; o backend nativo ativa a fase de partículas com arrays de structs, a renderização de luz ambiente com NEON / AVX2 e a antialiasing de brilhos sem ramificações
- A inferência de coordenadas de referência (`targets`) e a verificação de cliques (`verify`) envolvem apenas o cálculo dos estados do BLAKE3 e do WyRand, sem necessidade de codificar ou decodificar buffers de pixels
- Com a mesma configuração, valor de sal e semente, o Wasm-GC e o nativo produzem posições de acerto idênticas em cada coordenada
