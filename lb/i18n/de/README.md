# lb

Eine rein in MoonBit implementierte Bibliothek für Lastverteilung und exponentielle Backoff-Algorithmen, ohne externe Abhängigkeiten, die gleichzeitig die Zielumgebungen Native, Wasm-GC, Wasm und JS unterstützt.

Enthält entkoppelte Algorithmen für geglättetes gewichtetes Round-Robin, gleichwahrscheinliche sowie gewichtete zufällige Mischungen und abgeschnittene exponentielle Backoffs mit Jitter. Sie ist weder an eine Systemuhr noch an eine Zufallsquelle gebunden, was deterministische Unit-Tests und eine plattformübergreifende Wiederverwendung erleichtert.

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/lb",
}
```

Den exponentiellen Backoff- und den geglätteten gewichteten Round-Robin-Scheduler konfigurieren:

```moonbit
// Verzögerung für den attempt-ten Wiederherstellungsversuch berechnen, begrenzt durch eine Obergrenze und unter Anwendung der Jitter-Strategie
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Einen geglätteten gewichteten Round-Robin-Scheduler anhand der Gewichte erstellen
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Die Failover-Reihenfolge für den Slice der Kandidatenknoten in-place berechnen
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algorithmen und Merkmale

- `Swrr` nutzt bei gleichen Gewichten aller Knoten den schnellen Pfad des Round-Robin mit konstanter Laufzeit anhand eines Zeigers; bei ungleichen Gewichten bleibt die Verteilung geglättet, sodass Knoten mit hohem Gewicht keine aufeinanderfolgenden Lastspitzen erhalten
- `Swrr::order_subset`, `uniform_shuffle` und `weighted_shuffle` unterstützen alle die In-place-Umordnung basierend auf Indexbereichen, ohne zusätzliche Slice-Allokationen
- `Backoff::delay_ms` verwendet bitweise Operationen zur Begrenzung der Obergrenze sowie `Int64`-Arithmetik, um Überläufe bei Verschiebungen zu verhindern, und unterstützt die Jitter-Modi `None`, `Full` und `Equal`

## Schnittstellenbeschreibung

### Abgeschnittener exponentieller Backoff

- `Jitter`: Aufzählung der Jitter-Modi (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: Konfiguration erstellen und die Backoff-Dauer in Millisekunden berechnen

### Geglättetes gewichtetes Round-Robin und Mischungen

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: Den Scheduler-Zustand erstellen bzw. zurücksetzen
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: Den nächsten Knoten auswählen oder eine Prioritätsreihenfolge für den Kandidaten-Slice festlegen
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: Zufällige Mischungen ohne Zurücklegen, entweder mit gleichen oder unterschiedlichen Gewichten

### Fehlertypen

- `LbError`: Enthält `InvalidBackoff` und `InvalidWeights` und bietet die Methode `message()`

Quellcode und Tests finden sich unter [lb](https://github.com/anydb-run/api/tree/main/lb).
