# lru

Eine rein in MoonBit implementierte, hochperformante generische LRU-Cache-Bibliothek, die sowohl Native- als auch Wasm-GC-Ziele unterstützt.

Sie kombiniert ein statisches Index-Array mit den Indizes einer doppelt verketteten Liste und einer Liste zur Wiederverwendung freier Slots; nach der Aufwärmphase laufen Lesen, Schreiben und Auslagern in amortisierter konstanter Zeit ab, ohne häufige Allokation von Knotenobjekten; beim Auslagern, Löschen oder Verkleinern von Einträgen werden die Schlüssel-Wert-Referenzen automatisch geleert, damit der GC sie zeitnah freigeben kann.

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/lru",
}
```

Cache mit fester Kapazität erstellen, Treffer beim Abfragen hochstufen und Auslagerungsslots explizit reservieren:

```moonbit
// Cache mit maximaler Kapazität erstellen und Schlüssel-Wert-Paare einfügen
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Ein Lesetreffer verschiebt den Eintrag ans Ende der zuletzt verwendeten Einträge, peek behält dagegen die ursprüngliche Reihenfolge bei
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Vor dem Einfügen neuer Einträge kann der am längsten nicht verwendete Eintrag vorab ausgelagert werden, um externe Bereinigungsaufwände zu bündeln
let pre_evict = cache.evict_if_full()
```

## Design und Leistung

- Auf unterer Ebene wird die doppelt verkettete Liste mit ganzzahligen Indizes statt mit Heap-Zeigern verwaltet, wodurch der Scan-Aufwand des GC reduziert und die Cache-Lokalität verbessert wird
- Die Liste freier Slots arbeitet mit dem `Map[K, Int]`-Index zusammen, sodass `get`, `put` und `remove` alle konstante Zeitkomplexität aufweisen
- `evict_if_full()` und `pop_lru()` werden bereitgestellt und ermöglichen es übergeordneten Schichten (etwa dem Cache vorbereiteter PostgreSQL-Anweisungen), beim Auslagern die Nachrichten zum Schließen von Anweisungen synchron in denselben Netzwerk-Roundtrip zu bündeln
- Unterstützt die dynamische Anpassung der Kapazität zur Laufzeit (`resize`) sowie einen deaktivierten Modus bei einer Kapazität von null

## Schnittstellenbeschreibung

### Konstruktion und Kapazitätsabfrage

- `Lru(capacity)`: Erstellt den Cache anhand der maximalen Anzahl von Einträgen; bei nicht positiver Kapazität wird das Cache-Verhalten automatisch deaktiviert
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Abfragen oder dynamisches Verkleinern der Kapazität; bei Überschreiten der Obergrenze wird die Liste der ausgelagerten Einträge in LRU-Reihenfolge zurückgegeben

### Lese-, Schreib- und Auslagerungsoperationen

- `get(key)` / `peek(key)` / `contains(key)`: Suchen nach Einträgen; nur `get` aktualisiert die Reihenfolge der zuletzt verwendeten Einträge
- `peek_mru()` / `peek_lru()`: Zeigen den ersten bzw. letzten Eintrag an, ohne die Reihenfolge zu ändern
- `iter()`: Durchläuft die Schlüssel-Wert-Paare in der Reihenfolge von zuletzt verwendet bis am längsten nicht verwendet
- `put(key, val)` / `get_or_insert(key, init)`: Einfügen oder verzögertes Initialisieren; bei vollem Cache wird das ausgelagerte alte Schlüssel-Wert-Paar zurückgegeben
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Genaues Auslagern, Löschen einzelner Einträge oder Zurücksetzen des internen Speichers

Quellcode und Tests finden Sie unter [lru](https://atomgit.com/anydb/api/tree/main/lru).
