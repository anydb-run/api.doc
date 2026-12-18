# lru

Biblioteca de caché LRU xenérica de alto rendemento implementada integramente en MoonBit, compatible tanto con Native como con Wasm-GC.

Emprega un deseño con matriz de índices estáticos combinada con índices de lista enlazada dobre e unha lista de reciclaxe de prazas libres; tras o quecemento previo, as lecturas, escrituras e expulsións realízanse en tempo constante amortizado e sen asignacións frecuentes de obxectos nodo; ao expulsar, eliminar ou reducir a capacidade das entradas, limpa automaticamente as referencias ás claves e aos valores para que o GC as recolla a tempo.

## Exemplos de uso

Para importala en `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Crea unha caché de capacidade fixa, a promoción ao acertar nunha consulta e a reserva explícita de prazas de expulsión:

```moonbit
// Crea unha caché cun límite de capacidade e escribe pares clave-valor
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Un acerto de lectura móveo ao extremo de uso máis recente; peek mantén a orde orixinal
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Antes de escribir un elemento novo pódese expulsar previamente a entrada máis antiga para agrupar o custo da limpeza externa
let pre_evict = cache.evict_if_full()
```

## Deseño e rendemento

- Na capa inferior, os índices enteiros substitúen os punteiros de montón para manter a lista enlazada dobre, o que reduce a carga de escaneo do GC e mellora a localidade da caché
- A lista de prazas libres xunto co índice `Map[K, Int]` fai que `get`, `put` e `remove` teñan complexidade temporal constante
- Ofrece `evict_if_full()` e `pop_lru()`, o que permite que as capas superiores (como a caché de sentenzas precompiladas de PostgreSQL) combinen de forma sincronizada a mensaxe de peche da sentenza na mesma ida e volta de rede cando se produce a expulsión
- Admite o axuste dinámico da capacidade en tempo de execución (`resize`) e un modo de desactivación con capacidade cero

## Descrición das interfaces

### Construción e consulta da capacidade

- `Lru(capacity)`: constrúe a caché segundo o número máximo de entradas; unha capacidade non positiva desactiva automaticamente o comportamento da caché
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: consultan ou reducen dinamicamente a capacidade; se se supera o límite, devolve a lista de entradas expulsadas segundo a orde LRU

### Operacións de lectura, escritura e expulsión

- `get(key)` / `peek(key)` / `contains(key)`: buscan entradas; só `get` actualiza a orde de uso máis recente
- `peek_mru()` / `peek_lru()`: examinan as entradas da cabeza e da cola sen alterar a orde
- `iter()`: percorre os pares clave-valor desde o máis recentemente usado ata o máis antigo
- `put(key, val)` / `get_or_insert(key, init)`: escriben ou inicializan de xeito diferido; cando a capacidade está chea, devolven o par clave-valor antigo expulsado
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: expulsión precisa, eliminación dunha única entrada ou reinicio do almacenamento interno

O código fonte e as probas están en [lru](https://atomgit.com/anydb/api/tree/main/lru).
