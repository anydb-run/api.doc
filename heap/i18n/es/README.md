# heap

Biblioteca de montículos binarios mínimos genéricos y montículos mínimos indexados, implementada íntegramente en MoonBit, sin dependencias externas y compatible con los objetivos Native, Wasm-GC, Wasm y JS.

`MinHeap` ofrece una cola de prioridad ligera y la construcción de montículos de Floyd en tiempo lineal; `IndexedHeap` permite eliminar cualquier elemento y actualizar su prioridad en tiempo logarítmico mediante `Handle` con verificación de generación y época, lo que lo hace adecuado para la programación de temporizadores asíncronos y la expulsión de conexiones inactivas.

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Uso de un montículo mínimo ordinario y de un montículo mínimo indexado que permite eliminaciones y modificaciones dinámicas:

```moonbit
// Construir in situ un montículo en tiempo lineal y extraer el elemento mínimo
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Usar IndexedHeap para gestionar identificadores de tareas cuya prioridad pueda cancelarse o ajustarse en cualquier momento
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Diseño y características

- El hundimiento y el ascenso utilizan el desplazamiento de huecos para reducir el número de escrituras en el array por cada intercambio.
- `IndexedHeap` reutiliza el almacenamiento interno mediante una pila de ranuras libres y vacía inmediatamente las referencias al eliminar elementos para que el GC pueda recuperarlas.
- `Handle` incluye la generación de la ranura y la época de borrado para evitar que un identificador ya eliminado o vaciado opere por error sobre una entrada recién escrita.

## Documentación de la interfaz

### Montículo mínimo genérico

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: crea un montículo vacío según un `Compare` o un comparador personalizado.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: construye un montículo en tiempo lineal.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: operaciones para insertar y extraer elementos, así como reemplazar la raíz mediante un único hundimiento.

### Montículo mínimo indexado

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: crea un montículo mínimo indexado.
- `push(val)`: inserta un elemento y devuelve un `Handle` opaco que permite localizarlo.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: consulta o extrae la entrada mínima.
- `remove(handle)` / `update(handle, val)`: elimina o actualiza un nodo en tiempo logarítmico según su identificador y reordena el montículo; si el identificador ha caducado, devuelve `None`.
- `length()` / `is_empty()` / `clear()`: consulta la cantidad de elementos y vacía o reinicia el montículo, invalidando los identificadores antiguos.

El código fuente y las pruebas están disponibles en [heap](https://github.com/anydb-run/api/tree/main/heap).
