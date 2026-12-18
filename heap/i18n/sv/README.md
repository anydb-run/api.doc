# heap

Ett universellt binärt minsta-högstapelbibliotek samt ett indexerat minsta-högstapelbibliotek, helt implementerade i MoonBit, utan externa beroenden, med stöd för målen Native, Wasm-GC, Wasm och JS.

`MinHeap` erbjuder en lättviktig kö med prioriterade element samt Floyd-byggning i linjär tid. `IndexedHeap` stöder borttagning och prioriteringsuppdatering av valfria element inom logaritmisk tid genom `Handle` med generations- och epoch-validering, vilket passar för schemaläggning av asynkrona timers och borttagning av inaktiva anslutningar.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Använd en vanlig minsta-högstapel samt en indexerad minsta-högstapel som kan ändras och tas bort dynamiskt:

```moonbit
// Bygg högstacken in situ i linjär tid och ta ut det minsta elementet
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Använd IndexedHeap för att hantera uppgiftshandtag vars prioritet kan avbrytas eller justeras när som helst
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Design och egenskaper

- Ned- och uppfiltret använder hål-flyttning för att minska antalet skrivningar till arrayen vid varje byte.
- `IndexedHeap` återanvänder intern lagring genom en stack av lediga platser och rensar omedelbart referenser vid borttagning så att GC kan återvinna dem.
- `Handle` bär med sig platsens generation och nollställningsepok för att förhindra att redan borttagna eller rensade handtag av misstag opererar på nyskrivna poster.

## Gränssnittsbeskrivning

### Universell minsta-högstapel

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: Skapar en tom högstack med en `Compare` eller en anpassad jämförare.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Bygger högstacken i linjär tid.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: Lägger till i högstacken, tar ut element samt utför en enskild nedfiltning för att ersätta toppen.

### Indexerad minsta-högstapel

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: Skapar en indexerad minsta-högstapel.
- `push(val)`: Infogar ett element och returnerar ett ogenomskinligt `Handle` som kan användas för att lokalisera det.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: Hämtar eller tar ut den minsta posten.
- `remove(handle)` / `update(handle, val)`: Tar bort eller uppdaterar noden via handtaget inom logaritmisk tid och omordnar högstacken; om handtaget har blivit ogiltigt returneras `None`.
- `length()` / `is_empty()` / `clear()`: Hämtar antalet element samt rensar och återställer högstacken (vilket gör gamla handtag ogiltiga).

Källkod och tester finns i [heap](https://github.com/anydb-run/api/tree/main/heap).
