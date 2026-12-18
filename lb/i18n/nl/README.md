# lb

Een volledig in MoonBit geïmplementeerde bibliotheek voor load balancing en exponentiële backoff, zonder externe afhankelijkheden, die tegelijkertijd de doelen Native, Wasm-GC, Wasm en JS ondersteunt.

De algoritmen voor smooth weighted round-robin, gelijke kans en gewogen willekeurige shuffling, evenals truncated exponential backoff met jitter, zijn losgekoppeld en niet gebonden aan een systeemklok of willekeurige bron, wat deterministische unit tests en hergebruik over verschillende platforms vergemakkelijkt.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Configureer de exponentiële backoff en de smooth weighted round-robin-scheduler:

```moonbit
// Bereken de vertraging voor de attempt-de herverbinding, begrensd door een bovengrens en met toepassing van de jitter-strategie
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Maak een smooth weighted round-robin-scheduler op basis van gewichten
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Bereken ter plekke de failover-volgorde voor een slice van kandidaat-nodes
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmen en kenmerken

- Wanneer alle node-gewichten gelijk zijn, gebruikt `Swrr` een snelle cursor-round-robin-pad met constante tijd; bij ongelijke gewichten behoudt het een gelijkmatige verdeling om opeenvolgende pieken bij nodes met een hoog gewicht te voorkomen
- `Swrr::order_subset`, `uniform_shuffle` en `weighted_shuffle` ondersteunen allemaal ter plekke herschikken op basis van indexintervallen, zonder extra slice-allocatie
- `Backoff::delay_ms` gebruikt bitwise bewerkingen om de bovengrens af te kappen en `Int64`-arithmetiek om overflow bij verschuivingen te voorkomen, en ondersteunt de jitter-modi `None`, `Full` en `Equal`

## Interfacebeschrijving

### Truncated exponential backoff

- `Jitter`: enumeratie voor jitter-modi (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: construeert de configuratie en berekent de backoff in milliseconden

### Smooth weighted round-robin en shuffling

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: construeert en reset de schedulerstatus
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: selecteert de volgende node of bepaalt de prioriteitsvolgorde voor een kandidaat-slice
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: zonder terugplaatsen, respectievelijk met gelijke en gewogen kansen

### Fouttypes

- `LbError`: bevat `InvalidBackoff` en `InvalidWeights` en biedt een `message()`-methode

Zie [lb](https://github.com/anydb-run/api/tree/main/lb) voor de broncode en tests.
