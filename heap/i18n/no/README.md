# heap

Et bibliotek med et generelt binært minsteheap og et indekserbart minsteheap, implementert utelukkende i MoonBit uten eksterne avhengigheter. Støtter målene Native, Wasm-GC, Wasm og JS.

`MinHeap` tilbyr en lettvekts prioritetskø og Floyd-bygging i lineær tid. `IndexedHeap` støtter sletting og prioriteringsoppdatering av vilkårlige elementer i logaritmisk tid ved hjelp av `Handle`-objekter med generasjons- og epokesjekk, og egner seg for planlegging av asynkrone timer og fjerning av inaktive forbindelser.

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Bruk et vanlig minsteheap og et indekserbart minsteheap som støtter dynamisk sletting og endring:

```moonbit
// Bygg heapet in-place i lineær tid og fjern det minste elementet
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Bruk IndexedHeap til å administrere oppgavehåndtak som kan avbrytes eller ha prioriteten sin justert når som helst
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Design og funksjoner

- Ned- og oppfiltering bruker hullflytting for å redusere antallet skriveoperasjoner til arrayen ved hver utveksling
- `IndexedHeap` gjenbruker intern lagring ved hjelp av en stabel med ledige plasser og nullstiller referansene umiddelbart når elementer fjernes, slik at GC kan gjenbruke dem
- `Handle` bærer plassens generasjon og nullstillings-epoke for å forhindre at slettede eller tomme håndtak utilsiktet påvirker nyinnlagte oppføringer

## Grensesnitt

### Generelt minsteheap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: Oppretter en tom heap basert på `Compare` eller en tilpasset komparator
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Bygger heapet i lineær tid
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: Operasjoner for å legge til, fjerne og erstatte rotelementet med én nedfiltering

### Indekserbart minsteheap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: Oppretter et indekserbart minsteheap
- `push(val)`: Setter inn et element og returnerer et ugjennomsiktig `Handle` som kan brukes til å lokalisere det
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: Henter eller fjener den minste oppføringen
- `remove(handle)` / `update(handle, val)`: Sletter eller oppdaterer noden basert på håndtaket i logaritmisk tid og omorganiserer heapet. Returnerer `None` hvis håndtaket ikke lenger er gyldig
- `length()` / `is_empty()` / `clear()`: Henter antall elementer og tømmer/tilbakestiller (gjør gamle håndtak ugyldige)

Kildekode og tester finnes i [heap](https://github.com/anydb-run/api/tree/main/heap).
