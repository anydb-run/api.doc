# lb

MoonBit hutsean gauzatutako karga-balanziatzeko eta atzera-erretiratze esponentzialeko algoritmoen liburutegia; kanpoko mendekorik gabea, eta Native, Wasm-GC, Wasm eta JS helburuak batera onartzen ditu.

Bortiztasun-gehikuntza leuneko txandakatzea, probabilitate berdineko eta gehigarriko nahasketa ausarta, eta bortiztasunarekin batera esponentzial moztutako atzera-erretiratze algoritmoak abstraktu egiten ditu; ez da sistemaren orduarekin edo ausazko iturri batekin lotzen, eta horri esker proba unitario deterministak egitea eta plataformen artean berrerabiltzea errazten da.

## Erabilera-adibidea

Inportatu `moon.pkg` fitxategian:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfiguraatu atzera-erretiratze esponentziala eta bortiztasun-gehikuntza leuneko programatzailea:

```moonbit
// Kalkulatu attempt-erren birkonexio-atzerapena, gehieneko mugarekin eta bortiztasun-estrategiarekin
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Sortu bortiztasun-gehikuntza leuneko programatzailea gehigarrien arabera
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Kalkulatu tokian bertan hautatutako nodoen azpimultzoaren hutsuneetara lekualdatze-ordena
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmoak eta ezaugarriak

- `Swrr`-k denbora konstanteko kursoareko txandakatze-bide azkarra erabiltzen du nodo guztien gehigarriak berdinak direnean; gehigarriak desberdinak direnean, banaketa leuna mantentzen du, gehigarri handiko nodoek jarraian eta bat-batean erasotzea saihesteko.
- `Swrr::order_subset`, `uniform_shuffle` eta `weighted_shuffle` funtzioek guztiek indize-tarte baten arabera tokian bertan birkokatzea onartzen dute, slice-ak gehigarririk esleitu gabe.
- `Backoff::delay_ms` funtzioak bit-operazioak erabiltzen ditu gehieneko muga mozteko eta `Int64` aritmetika, desplazamendu-gehiegikeria saihesteko; `None`, `Full` eta `Equal` bortiztasun-ereduak onartzen ditu.

## Interfazeen deskribapena

### Atzera-erretiratze esponentzial moztua

- `Jitter`: bortiztasun-ereduen enumerazioa (`None`, `Full` eta `Equal`).
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: konfigurazio bat sortzen du eta atzera-erretiratzearen milisegundoak kalkulatzen ditu.

### Bortiztasun-gehikuntza leuneko txandakatzea eta nahasketa

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: programatzailearen egoera sortzen eta berrezartzen dute.
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: hurrengo nodoa hautatzen dute, edo hautatutako slice-aren lehentasun-ordena ezartzen dute.
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: itzulerarik gabeko probabilitate berdineko nahasketa eta gehigarrien arabera egindako nahasketa.

### Oker motak

- `LbError`: `InvalidBackoff` eta `InvalidWeights` barne hartzen ditu, eta `message()` metodoa eskaintzen du.

Iturburu-kodea eta probak [lb](https://github.com/anydb-run/api/tree/main/lb) direktorioan daude.
