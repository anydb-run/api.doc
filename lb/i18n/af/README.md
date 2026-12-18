# lb

’n Biblioteek vir lasbalansering- en eksponensiële terugslagalgoritmes wat suiwer in MoonBit geïmplementeer is, met geen eksterne afhanklikhede nie en ondersteuning vir Native-, Wasm-GC-, Wasm- en JS-teikens.

Die algoritmes vir gladde geweegde rondomloop, ewekansige en geweegde lukrake deurmekaarskikking, asook afgekapte eksponensiële terugslag met jitter, is afgesonder en is nie aan ’n stelselklok of willekeurigheidsbron gebonde nie. Dit vergemaklik deterministiese eenheidstoetse en hergebruik op verskillende platforms.

## Gebruiksvoorbeeld

Voeg dit by `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigureer eksponensiële terugslag en ’n gladde geweegde rondomloopskeduleerder:

```moonbit
// Bereken die herverbindingsvertraging vir die attempt-de poging, kap dit by die bogrens af en pas die jitter-strategie toe
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Skep ’n gladde geweegde rondomloopskeduleerder volgens gewigte
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Bereken ter plekke die failover-volgorde van die kandidaatnodus-sny
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmes en kenmerke

- `Swrr` neem die vinnige pad met kursorrondomloop in konstante tyd wanneer al die nodusse se gewigte gelyk is; by ongelyke gewigte behou dit ’n gladde verspreiding om opeenvolgende uitbarstings by nodusse met hoë gewigte te vermy
- `Swrr::order_subset`, `uniform_shuffle` en `weighted_shuffle` ondersteun almal herordening ter plekke oor indeksintervalle, sonder bykomende snytoewysings
- `Backoff::delay_ms` gebruik bisbewerkings om die bogrens af te kap en `Int64`-rekenkunde om oorloop tydens verskuiwings te voorkom, en ondersteun `None`-, `Full`- en `Equal`-jitter

## Koppelvlakbeskrywing

### Afgekapte eksponensiële terugslag

- `Jitter`: ’n opsomming van jitter-modusse (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: konstrueer die konfigurasie en bereken die terugslagvertraging in millisekondes

### Gladde geweegde rondomloop en deurmekaarskikking

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: skep die skeduleerder en stel sy toestand terug
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: kies die volgende nodus of bepaal ’n prioriteitsvolgorde vir die kandidaatsny
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: gelykgewigte en geweegde deurmekaarskikking sonder terugplasing

### Fouttipes

- `LbError`: bevat `InvalidBackoff` en `InvalidWeights`, en bied die `message()`-metode

Sien [lb](https://github.com/anydb-run/api/tree/main/lb) vir die bronkode en toetse.
