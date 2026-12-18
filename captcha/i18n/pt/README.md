# captcha

Biblioteca de geração e verificação de CAPTCHA com partículas de luz, com suporte a alvos Native, Wasm, Wasm-GC e JS.

A imagem do desafio é renderizada como uma animação WebP dinâmica, dependendo internamente do [webp](https://github.com/anydb-run/api/tree/main/webp) para codificação de animação com perdas, e utiliza a derivação determinística de chaves via [blake3](https://github.com/anydb-run/api/tree/main/blake3) e o fluxo pseudorandomizado WyRand para garantir que as áreas de acerto sem estado sejam idênticas à implementação em Rust, coordenada a coordenada.

## Exemplos de uso

Importar em `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Gerar o CAPTCHA, renderizar dicas interativas e persistir assincronamente e verificar os cliques do usuário:

```moonbit
// Modo de função pura sem I/O (adequado para cenários em que o hospedeiro controla o armazenamento assíncrono)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// O hospedeiro grava assincronamente no armazenamento, exclui a seed atomicamente durante a verificação e, em seguida, compara as coordenadas do clique
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Modo com Store assíncrona (suporta suspensão de corrotinas para integração com armazenamento backend)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Gera o desafio e grava assincronamente no store (com expiração em ttl_s~ segundos)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips contém os gráficos de dica SVG em ordem; ch.rounds[0].webp contém o fluxo de bytes WebP dinâmico

// Durante a verificação, aciona a exclusão atômica de seed (del(seed)) e revoga a seed após validação
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Usar funções independentes para derivar a área de acerto ou gerar um único desafio:

```moonbit
// Apenas deriva os pontos de verificação, sem renderizar a imagem
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderiza de forma independente os gráficos interativos e o WebP dinâmico de uma rodada específica
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Documentação da API

### Contrato de armazenamento assíncrono

- `Store`: característica de armazenamento assíncrono de estado de desafio por corrotina, incluindo `async fn put(Self, Bytes, ttl_s~ : Int32)` (grava a seed e o tempo de expiração em segundos) e `async fn del(Self, Bytes) -> Bool` (exclui atomicamente e retorna se a seed era válida)
- `MemStore(max_entries?, now_ms?)`: implementação de referência de `Store` em memória, com limite máximo de entradas e callback de relógio personalizável

### Pontos de entrada para geração e verificação

- `Config` / `Config::default()`: configura a largura e a altura da tela, a qualidade da codificação, o tempo de expiração, o número de rodadas e a tolerância de acerto
- `create_challenge(cfg, salt, seed)`: função pura sem I/O que gera um `Challenge` contendo todas as rodadas
- `verify_clicks(cfg, salt, seed, clicks)`: função pura sem I/O que verifica as coordenadas dos cliques e o estado de acerto nos círculos, sem alocações extras
- `Captcha(store, salt, config?)`: vincula o salt de implantação `salt`, uma configuração opcional `Config` e o backend de armazenamento, além de validar os parâmetros
- `Captcha::create_with_seed(seed)`: gera assincronamente um `Challenge` e o grava no `store` via `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: aciona a chamada de consumo atômico `del(seed)` e verifica as coordenadas dos cliques
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: retorna todos os `Target` (centros e raios de acerto) com base em um algoritmo de layout determinístico e verifica se uma coordenada está dentro de um alvo
- `generate_round(cfg, salt, seed, round_idx)`: renderiza de forma independente a imagem e as dicas SVG de uma única `Round`

### Constantes e erros

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: restrições para o tamanho do salt, o tamanho da seed, o tempo de expiração padrão, o número máximo de seeds em cache e o número máximo de rodadas
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, com método `message()`

## Projeto da arquitetura

- Derivação criptográfica determinística: utiliza o `hash_uint64_block` do [blake3](https://github.com/anydb-run/api/tree/main/blake3) para derivar seeds em registradores escalares sem alocação, combinado com o WyRand para garantir a consistência das coordenadas de acerto entre diferentes backends
- Fundo de luz ambiente e processamento em lote de partículas: a distribuição das partículas pré-calcula componentes de fase de seno e cosseno em um array de estruturas; o backend Native acelera a renderização da luz ambiente e a sobreposição sem ramificação de pontos de luz em ARM64 NEON e x86_64 AVX2 por meio de extensões C/SIMD, enquanto os demais backends executam caminhos escalares ou SWAR e descartam áreas invisíveis com base em caixas delimitadoras

## Avaliação de desempenho

${ ./bench.md }

O programa de benchmark e a configuração de análise de tempo estão em [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
