# lb

Visiškai „MoonBit" implementuota apkrovos balansavimo ir eksponentinio atidėjimo algoritmo biblioteka, neturinti išorinių priklausomybių, palaikanti „Native", „Wasm-GC", „Wasm" ir „JS" taikinius.

Išskirtos sklandaus svertinio ciklinio pasirinkimo, vienodų tikimybių ir svertinio atsitiktinio maišymo bei apkarpyto eksponentinio atidėjimo su triukšmu algoritmai; nesusieti su sistemos laikrodžiu ar atsitiktinių skaičių šaltiniu, todėl tinka deterministiškam vienetiniam testavimui ir tarpplatforminiam naudojimui.

## Naudojimo pavyzdys

Įtraukti į `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Nustatyti eksponentinio atidėjimo ir sklandaus svertinio ciklinio pasirinkimo tvarkytuvus:

```moonbit
// Apskaičiuoti perklausos atidėjimą `attempt`-ajam bandymui, taikant viršutinę ribą ir triukšmo strategiją
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Sukurti sklandaus svertinio ciklinio pasirinkimo tvarkytuvą pagal svorius
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Vietoje apskaičiuoti perkėlimo tvarką parinktų mazgų segmentui
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmai ir savybės

- Kai visų mazgų svoriai vienodi, `Swrr` naudoja konstantinio laiko žymeklio ciklinio pasirinkimo greitąjį kelią; kai svoriai skiriasi, išlaiko tolygų paskirstymą ir neleidžia didesnio svorio mazgams apdoroti užklausų bangomis
- `Swrr::order_subset`, `uniform_shuffle` ir `weighted_shuffle` palaiko vietinę perkūrimą pagal indeksų intervalą, neskiriant papildomo segmento
- `Backoff::delay_ms` bitinėmis operacijomis apkarpo viršutinę ribą, o `Int64` aritmetika apsaugo nuo perliejimo poslinkio metu; palaikomi triukšmo režimai `None`, `Full` ir `Equal`

## Sąsajų aprašymas

### Apkarpytas eksponentinis atidėjimas

- `Jitter`: triukšmo režimų enumas (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: sukuria konfigūraciją ir apskaičiuoja atidėjimą milisekundėmis

### Sklandus svertinis ciklinis pasirinkimas ir maišymas

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: sukuria ir nulinėmis reikšmėmis atnaujina tvarkytuvo būseną
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: pasirenka kitą mazgą arba nustato prioritetų seką parinktų mazgų segmentui
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: atsitiktinis maišymas be grąžinimo, atitinkamai vienodais ir skirtingais svoriais

### Klaidų tipai

- `LbError`: apima `InvalidBackoff` ir `InvalidWeights` bei metodą `message()`

Šaltinio kodą ir testus rasite kataloge [lb](https://github.com/anydb-run/api/tree/main/lb).
