# lru

Visokozmogljiva knjižnica za splošni predpomnilnik LRU, povsem implementirana v MoonBitu, ki podpira ciljni platformi Native in Wasm-GC.

Zasnova združuje statično indeksno polje s kazalci na dvoverižno povezani seznam ter seznamom praznih mest za ponovno uporabo. Po predhodnem ogrevanju imajo branje, zapis in izločitev amortizirano konstantno časovno zahtevnost, brez pogostega alokiranja objektov vozlišč. Ob izločitvi, odstranitvi ali zmanjšanju prostornine se reference na ključe in vrednosti samodejno počistijo, da jih GC pravočasno reši.

## Primer uporabe

Uvozite v `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Ustvarite predpomnilnik z določeno prostornino, dvignite zadetke po vrstnem redu in eksplicitno rezervirajte mesta za izločitev:

```moonbit
// Ustvari predpomnilnik z omejitvijo prostornine in vanj shrani par ključ–vrednost
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Zadetek pri branju elementa premakne na konec najbolj nedavnih uporab, peek pa ohrani obstoječi vrstni red
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Pred zapisom novega elementa lahko vnaprej izločimo element, najdlje neuporabljenega, in s tem združimo stroške zunanjega čiščenja
let pre_evict = cache.evict_if_full()
```

## Zasnova in zmogljivost

- V osnovi dvoverižno povezani seznam vzdržuje s celoštevilkimi indeksi namesto s kazalci na kup, kar zmanjša obremenitev pregledovanja GC in izboljša lokalnost predpomnilnika
- Seznam praznih mest v kombinaciji z indeksom `Map[K, Int]` zagotavlja konstantno časovno zahtevnost za `get`, `put` in `remove`
- Na voljo sta `evict_if_full()` in `pop_lru()`, ki omogočata nadrejenim sistemom, kot je predpomnilnik predkompiliranih poizvedb v PostgreSQL, da ob izločitvi sporočila o zaprtih poizvedbah združijo v isti omrežni krog
- Podpira dinamično prilagajanje prostornine med izvajanjem (`resize`) in način onemogočanja pri ničelni prostornini

## Opis vmesnika

### Ustvarjanje in preverjanje prostornine

- `Lru(capacity)`: ustvari predpomnilnik glede na največje število elementov; negativna ali ničelna prostornina samodejno onemogoči predpomnilnik
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: preverjajo prostornino ali jo dinamično zmanjšujejo; če je omejitev presežena, vrnejo seznam izločenih elementov v vrstnem redu LRU

### Branje, zapis in izločitev

- `get(key)` / `peek(key)` / `contains(key)`: iščejo element; samo `get` posodobi vrstni red nedavnih uporab
- `peek_mru()` / `peek_lru()`: prikazujeta prva in zadnja elementa, ne da bi spremenila vrstni red
- `iter()`: prehaja po parih ključ–vrednost od najnovejših uporab do najstarejših
- `put(key, val)` / `get_or_insert(key, init)`: zapišeta ali odložita inicializacijo; ko je prostornina polna, vrneta izločeni stari par ključ–vrednost
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: natančna izločitev, odstranitev posameznega elementa ali ponovna nastavitev notranjega shranjevanja

Virno kodo in teste najdete v [lru](https://atomgit.com/anydb/api/tree/main/lru).
