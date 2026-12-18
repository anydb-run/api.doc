# lb

Biblioteca de algoritmos de balanceamento de carga e backoff exponencial implementada puramente em MoonBit, sem dependências externas, com suporte simultâneo aos alvos Native, Wasm-GC, Wasm e JS.

Separa os algoritmos de round-robin ponderado suave, embaralhamento uniforme e ponderado, e backoff exponencial truncado com jitter, sem vínculo com o relógio do sistema nem com fontes de aleatoriedade, facilitando testes unitários determinísticos e reutilização multiplataforma.

## Exemplo de uso

Para importar no `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Configure o backoff exponencial e o agendador de round-robin ponderado suave:

```moonbit
// Calcula o atraso da reconexão da tentativa `attempt`, com teto máximo e aplicação da estratégia de jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Cria um agendador de round-robin ponderado suave com base nos pesos
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Calcula in-place a ordem de failover da fatia de nós candidatos
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmos e recursos

- `Swrr` usa um caminho rápido de round-robin com cursor em tempo constante quando todos os nós têm pesos iguais; com pesos desiguais, mantém uma distribuição suave, evitando rajadas consecutivas em nós de alto peso
- `Swrr::order_subset`, `uniform_shuffle` e `weighted_shuffle` suportam reordenação in-place com base em intervalos de índices, sem alocação adicional de fatias
- `Backoff::delay_ms` usa operações bit a bit para truncar o limite superior e aritmética `Int64` para prevenir overflow por deslocamento, suportando jitter `None`, `Full` e `Equal`

## Descrição da interface

### Backoff exponencial truncado

- `Jitter`: enumeração de modos de jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: constrói a configuração e calcula o atraso de backoff em milissegundos

### Round-robin ponderado suave e embaralhamento

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: constrói e redefine o estado de agendamento
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: seleciona o próximo nó ou estabelece a sequência de prioridade para a fatia de candidatos
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: embaralhamento uniforme e ponderado sem reposição

### Tipos de erro

- `LbError`: inclui `InvalidBackoff` e `InvalidWeights`, fornece o método `message()`

Veja o código-fonte e os testes em [lb](https://github.com/anydb-run/api/tree/main/lb).
