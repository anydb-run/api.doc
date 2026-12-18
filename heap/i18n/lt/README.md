# heap

Visiškai „MoonBit" kalba parašyta universali binarinės minimalios krūvos ir indeksuojamos minimalios krūvos biblioteka, be išorinių priklausomybių, palaikanti „Native", „Wasm-GC", „Wasm" ir „JS" taikinius.

„MinHeap" suteikia lengvą prioritetų eilę ir tiesine laiko sudėtingumu sukurtą Floido krūvą, o „IndexedHeap" per kartos ir epochos patikras turinčius „Handle" leidžia logaritmine laiko sudėtingumu šalinti bet kurį elementą ir atnaujinti jo prioritetą – tinka asinchroninių laikmačių planavimui ir nenaudojamų jungčių išmetimui.

## Naudojimo pavyzdžiai

Įtraukite į „moon.pkg":

```moonbit
import {
  "anydb/api/heap",
}
```

Paprasta minimalioji krūva ir indeksuota minimalioji krūva, kurioje elementus galima dinamiškai šalinti bei keisti:

```moonbit
// Tiesine laiko sudėtingumu sukuriamas krūva vietoje ir išimamas mažiausias elementas
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// „IndexedHeap" naudojama užduočių rankoms valdyti, kurių prioritetą galima bet kada atšaukti arba pakeisti
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Projektavimas ir savybės

- Kritimas žemyn ir kilimas aukštyn naudoja skylės poslinkį, taip mažinant masyvo rašymų skaičių kiekvieno maino metu
- „IndexedHeap" per laisvų langų stebą pakartotinai naudoja vidinę atmintį, o pašalinus elementą iškart išvalomos nuorodos, kad atliekaininkas galėtų ją atgauti
- „Handle" neša langos kartą ir išvalymo epochą, todėl ištrinta ar išvalyta ranka netyčia neveikia naujausiai įrašyto elemento

## Sąsajos aprašymas

### Universali minimalioji krūva

- „MinHeap(capacity?)" / „MinHeap::by(less, capacity?)": sukuria tuščią krūvą pagal „Compare" arba pasirinktą palyginimo funkciją
- „MinHeap::from_array(items)" / „MinHeap::from_array_by(items, less)": tiesine laiko sudėtingumu sukuriamas krūva
- „push(val)" / „pop()" / „peek()" / „replace_top(val)" / „length()" / „is_empty()" / „clear()": įterpimas į krūvą, išėmimas ir vienkartinis viršūnės pakeitimas kritimo žemyn operacija

### Indeksuota minimalioji krūva

- „IndexedHeap(capacity?)" / „IndexedHeap::by(less, capacity?)": sukuria indeksuotąją minimaliąją krūvą
- „push(val)": įterpia elementą ir grąžina nepermatomą „Handle", kurį galima naudoti elementui surasti
- „pop()" / „peek()" / „get(handle)" / „contains(handle)": užklauso arba išima mažiausią elementą
- „remove(handle)" / „update(handle, val)": pagal ranką logaritmine laiko sudėtingumu pašalina arba atnaujina mazgą ir pertvarko krūvos tvarką; rankai tapus negaliojančiai grąžina „None"
- „length()" / „is_empty()" / „clear()": tikrina elementų skaičių, išvalo ir nulinuoja krūvą (senos rankos tampa negaliojančios)

Šaltinio kodas ir testai – [heap](https://github.com/anydb-run/api/tree/main/heap).
