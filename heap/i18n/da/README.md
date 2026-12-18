# heap

Generelt binært minimumsheap samt indekseret minimumsheap implementeret udelukkende i MoonBit, uden eksterne afhængigheder, med understøttelse af Native, Wasm-GC, Wasm og JS.

`MinHeap` tilbyder en letvægts-prioritetskø og Floyd-bygning af heapet i lineær tid; `IndexedHeap` understøtter sletning og opdatering af prioriteter for vilkårlige elementer i logaritmisk tid via `Handle` med generations- og æra-validering, velegnet til asynkron timer-planlægning og udmeldning af inaktive forbindelser.

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Brug et almindeligt minimumsheap samt et indekseret minimumsheap med dynamisk sletning og ændring:

```moonbit
// Byg heapet in-place i lineær tid, og fjern det mindste element
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Brug IndexedHeap til at administrere opgavehåndtag, hvis prioritet kan annulleres eller justeres til enhver tid
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Design og egenskaber

- Ned- og opfiltrering bruger flytning af hulrum for at reducere antallet af arrayskrivninger ved hver udveksling
- `IndexedHeap` genbruger intern lagerplads via en stak af ledige pladser og rydder referencerne straks ved fjernelse af elementer, så GC kan genindvinde dem
- `Handle` medfører pladsgeneration og nulstillingsæra for at undgå, at slettede eller ryddede håndtag utilsigtet påvirker nytilføjede poster

## Grænseflader

### Generelt minimumsheap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: Opret et tomt heap baseret på `Compare` eller en brugerdefineret komparator
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Byg heapet i lineær tid
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: Føj til heapet, fjern fra heapet samt udskiftning af toppelement med enkelt nedfiltrering

### Indekseret minimumsheap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: Opret et indekseret minimumsheap
- `push(val)`: Indsæt et element, og returnér et ugennemsigtigt `Handle` til lokalisering
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: Hent eller fjern den mindste post
- `remove(handle)` / `update(handle, val)`: Slet eller opdater noden og genordn heapet i logaritmisk tid via håndtaget; returnér `None`, hvis håndtaget er ugyldigt
- `length()` / `is_empty()` / `clear()`: Få elementantal, kontroller om tomt, og ryd nulstilling (gør gamle håndtag ugyldige)

Se kildekode og test i [heap](https://github.com/anydb-run/api/tree/main/heap).
