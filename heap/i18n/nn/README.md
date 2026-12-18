# heap

Ein generelt binært minsteheap og eit indeksert minsteheap, implementert reint i MoonBit utan eksterne avhengnader, med støtte for Native, Wasm-GC, Wasm og JS som målplattformar.

`MinHeap` tilbyr ei lettvekts prioritetskø og Floyd-bygging av heapet i lineær tid, medan `IndexedHeap` støttar fjerning og prioriteringsoppdatering av vilkårleg element i logaritmisk tid gjennom `Handle` med generasjon- og epokekontroll, og er egna for planlegging av asynkrona timarar og fjerning av inaktive samband.

## Bruksempel

Inkluder i `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Bruk eit vanleg minsteheap og eit indeksert minsteheap som kan endrast og fjernast dynamisk:

```moonbit
// Bygg heapet in-place i lineær tid og popp det minste elementet
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Bruk IndexedHeap til å administrere oppdragshandtak som når som helst kan avbrytast eller få prioriteten endra
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Design og eigenskapar

- Ned- og oppfiltering nyttar flytting av hol for å redusere talet på skriveoperasjonar i tabellen ved kvar bytte
- `IndexedHeap` gjenbrukar intern lagring gjennom ei stabel med ledige plassar, og tømmer referansane straks eit element fjernast, slik at GC kan gjenvinne dei
- `Handle` ber på seg generasjonstalet for plassen og epoketalet for siste tøming, slik at fjerna eller tømde handtak ikkje feilaktig blir brukte på nyleg skrive oppføringar

## Grensesnitt

### Generelt minsteheap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: Opprettar eit tomt heap med `Compare` eller ein tilpassa komparator
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Byggjer heapet i lineær tid
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: Operasjonar for innsletting, uttak og éin nedfiltering for å erstatte rotelementet

### Indeksert minsteheap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: Opprettar eit indeksert minsteheap
- `push(val)`: Set inn eit element og returnerer eit ikkje-gjennomsiktig `Handle` som kan brukast til å lokalisere det
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: Spør etter eller henta ut den minste oppføringa
- `remove(handle)` / `update(handle, val)`: Fjern eller oppdater noden basert på handtaket i logaritmisk tid og omordne heapet, returnerer `None` dersom handtaket er ugyldig
- `length()` / `is_empty()` / `clear()`: Spør etter talet på element, og tøm eller nullstill (gjeld gamle handtak ugyldige)

Kjeldetekst og testar finst i [heap](https://github.com/anydb-run/api/tree/main/heap).
