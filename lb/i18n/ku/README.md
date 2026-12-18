# lb

Pirtûkek algorîtmayên hevsengkirina barê û vegerandina eksponansiyel a bi tenê bi MoonBit hatiye pîşekirin, sifir girêdayîbûnên derveyî, û hedefên Native, Wasm-GC, Wasm û JS hemû piştgirî dike.

Algorîtmayên wekî gerîna bi giraniya nerm, tevlihevkirina bi îhtîmala wekhev û bi giranî, herwiha vegerandina eksponansiyel a qutkirî bi hejandinê ji hev veqetandine; bi saeta pergalê an çavkaniya tesadufiyê nayê girêdan, ji bo ceribandinên diyarker ên yekane û ji nû ve bikaranîna di navbera platforman de hêsan e.

## Mînaka bikaranînê

Di `moon.pkg` de bixin:

```moonbit
import {
  "anydb/api/lb",
}
```

Vegerandina eksponansiyel û rêkxerê gerîna bi giraniya nerm saz bikin:

```moonbit
// Derengiya girêdana nû ya li hewla attempt hesab bikin; bi sînorê herî bilind tê sînordarkirin û stratejiya hejandinê tê sepandin
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Rêkxerê gerîna bi giraniya nerm li gorî giraniyan ava bikin
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Rêza veguhastina kêşeyê ji bo parçeya girêkên namzet bi cih hesab bikin
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algorîtmay û taybetmendî

- Gava giraniya hemû girêkan wekhev be, `Swrr` rêya bilez a gerîna bi kursorê ya dema sabît bi kar tîne; dema giranî ne wekhev bin, belavbûneke nerm diparêze da ku girêkên bi giraniya bilind bi awayekî peywendî neyên hilbijartin
- `Swrr::order_subset`, `uniform_shuffle` û `weighted_shuffle` hemû piştgirî didin ji nû ve rêzkirina bi cih li ser bingeha navbera indeksan, bêyî veqetandina parçeyên zêde
- `Backoff::delay_ms` bi hesabkirina bitanî sînorê herî bilind qut dike û bi hesabkirina `Int64` ji zêdebûna ji sînorê şeftê diparêze; hejandinên `None`, `Full` û `Equal` piştgirî dike

## Şîroveya navgînên APIyê

### Vegerandina eksponansiyel a qutkirî

- `Jitter`: Enuma modên hejandinê (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: Konfîgurasyonê ava dike û dema vegerandinê bi mîlîçirkeyan hesab dike

### Gerîna bi giraniya nerm û tevlihevkirin

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: Rewşa rêkxistinê ava dike û ji nû ve saz dike
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: Girêka din hilbijêre an jî ji bo parçeya namzetan rêza pêşengiyê saz bike
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: Tevlihevkirina bê vegerandin a bi giraniya wekhev û bi giranî

### Cureyên xeletiyê

- `LbError`: `InvalidBackoff` û `InvalidWeights` dihewîne û rêbaza `message()` pêşkêş dike

Ji bo koda çavkanî û ceribandinan li [lb](https://github.com/anydb-run/api/tree/main/lb) binêre.
