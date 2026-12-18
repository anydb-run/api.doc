# heap

Biblioteca de heap mínimo binário e heap mínimo indexado, implementada puramente em MoonBit, sem dependências externas, com suporte para os alvos Native, Wasm-GC, Wasm e JS.

O `MinHeap` oferece uma fila de prioridade leve e a construção de heap de Floyd em tempo linear; o `IndexedHeap` suporta a remoção e a atualização de prioridade de qualquer elemento em tempo logarítmico por meio de `Handle` com verificação de geração e era, sendo adequado para agendamento de temporizadores assíncronos e expulsão de conexões ociosas.

## Exemplos de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Use o heap mínimo comum e o heap mínimo indexado, que permite exclusões e alterações dinâmicas:

```moonbit
// Constrói o heap in loco em tempo linear e remove o elemento mínimo
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Usa o IndexedHeap para gerenciar handles de tarefas cuja prioridade pode ser cancelada ou ajustada a qualquer momento
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Projeto e recursos

- A propagação para baixo e para cima utiliza o deslocamento de buracos, reduzindo o número de gravações no array a cada troca
- O `IndexedHeap` reutiliza o armazenamento interno por meio de uma pilha de slots ociosos e zera imediatamente as referências ao remover elementos, permitindo que sejam coletados pelo GC
- O `Handle` carrega a geração do slot e a era de zeramento, evitando que handles já excluídos ou esvaziados operem erroneamente sobre novas entradas

## Documentação da interface

### Heap mínimo universal

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: cria um heap vazio com base em um `Compare` ou em um comparador personalizado
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: constrói o heap em tempo linear
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operações para inserir e remover elementos do heap, além de substituir o topo com uma única propagação para baixo

### Heap mínimo indexado

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: cria um heap mínimo indexado
- `push(val)`: insere um elemento e retorna um `Handle` opaco que pode ser usado para localizá-lo
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: consulta ou remove a entrada mínima
- `remove(handle)` / `update(handle, val)`: exclui ou atualiza o nó correspondente ao handle em tempo logarítmico e reorganiza a ordem do heap; se o handle estiver inválido, retorna `None`
- `length()` / `is_empty()` / `clear()`: consulta a quantidade de elementos e esvazia e reinicia o heap (invalidando handles antigos)

O código-fonte e os testes estão em [heap](https://github.com/anydb-run/api/tree/main/heap).
