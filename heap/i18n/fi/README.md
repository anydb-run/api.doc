# heap

Täysin MoonBitilla toteutettu yleinen binääri-miiniheap- ja indeksoitu miiniheap-kirjasto ilman ulkoisia riippuvuuksia, joka tukee kohteita Native, Wasm-GC, Wasm ja JS.

`MinHeap` tarjoaa kevyen prioriteettijonon ja lineaarisen ajan Floyd-heapinrakennuksen. `IndexedHeap` tukee millä tahansa elementillä logaritmisessa ajassa tapahtuvaa poistoa ja prioriteetin päivitystä sukupolvi- ja aikakausitarkistuksilla varustettujen `Handle`-käsitteiden kautta. Soveltuu asynkronisten ajastimien ajoitukseen ja yhteyksien tyhjäkäynnin purkuun.

## Käyttöesimerkki

Tuonti tiedostoon `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Tavallisen miiniheapin ja dynaamisesti poistettavan ja muokattavan indeksoitun miiniheapin käyttö:

```moonbit
// Rakenna heap paikan päällä lineaarisessa ajassa ja poista pienin elementti
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Käytä IndexedHeapia hallitsemaan tehtävähandleita, joiden prioriteetin voi milloin tahansa peruuttaa tai säätää
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Suittelu ja ominaisuudet

- Alaspäin- ja ylöspäin siirrossa käytetään aukon siirtämistä, mikä vähentää taulukon kirjoittamisten määrää jokaisessa vaihdossa
- `IndexedHeap` kierrättää sisäistä muistia tyhjien paikkojen pinon avulla ja tyhjentää viittaukset välittömästi elementin poiston yhteydessä, jotta GC voi vapauttaa muistin
- `Handle` sisältää paikan sukupolven ja nollauksen aikakauden, mikä estää jo poistettuja tai tyhjennettyjä handleita virheellisesti vaikuttamasta uusiin kirjauksiin

## Rajapintaselite

### Yleinen miiniheap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: Luo tyhjä heap `Compare`:n tai mukautetun vertailufunktion perusteella
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Lineaarisen ajan heapin rakennus
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: Lisäys heapiin, poisto heapista sekä yksittäinen alaspäin siirto, joka korvaa huipun

### Indeksoitu miiniheap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: Luo indeksoitu miiniheap
- `push(val)`: Lisää elementti ja palauttaa epäselvän `Handle`-käsitteen, jolla sijainti voidaan määrittää
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: Hae tai poista pienin alkio
- `remove(handle)` / `update(handle, val)`: Poista tai päivitä solmu handleen perusteella logaritmisessa ajassa ja järjestä heapin järjestys uudelleen. Jos handle on vanhentunut, palautetaan `None`
- `length()` / `is_empty()` / `clear()`: Alkioden määrän tarkistus ja tyhjennys/nollaus (vanhentaa aiemmat handleet)

Lähdekoodi ja testit löytyvät osoitteesta [heap](https://github.com/anydb-run/api/tree/main/heap).
