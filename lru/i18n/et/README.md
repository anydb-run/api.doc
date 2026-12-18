# lru

Puhtalt MoonBis rakendatud suure jõudlusega üldotstarbeline LRU-puhvri teek, mis toetab nii Native kui ka Wasm-GC sihtmärki.

Kasutab staatilise indeksimassiivi, kahepoolse ahela indeksite ja vabade pesade taaskasutusahela disaini; pärast eelsoojendust toimuvad lugemine, kirjutamine ja kõrvaldamine amortiseeritult konstantse ajaga ning sõlmeobjekte ei eraldata sagedasti; kirje kõrvaldamisel, kustutamisel või mahupiirangu vähendamisel tühjendatakse võtme-väärtuse viited automaatselt, et GC saaks need õigeaegselt vabastada.

## Kasutusnäide

Impordi failis `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Fikseeritud mahuga puhvri loomine, päringutabamuse tõstmine ja kõrvaldamispesade selgesõnaline reserveerimine:

```moonbit
// Loo maksimaalse mahuga puhver ja kirjuta võtme-väärtuse paarid
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Lugemisel tabamus viiakse element hiljutiseima kasutuse otsa, peek aga säilitab algse järjekorra
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Enne uue kirje kirjutamist võib eelnevalt kõrvaldada kõige kauem kasutamata kirje, et ühendada väline puhastuskulu
let pre_evict = cache.evict_if_full()
```

## Disain ja jõudlus

- Aluskiht haldab kahepoolset ahelat täisarvuliste indeksitega hunnikviitete asemel, vähendades GC skaneerimiskoormust ja parandades puhvri lokaalsust
- Vabade pesade ahel koos `Map[K, Int]` indeksiga tagab, et `get`, `put` ja `remove` on kõik konstantse ajakompleksusega
- Pakub `evict_if_full()` ja `pop_lru()`, võimaldades ülemisel kihil (nt PostgreSQLi eelkompileeritud lausete puhver) kõrvaldamise hetkel sünkroonselt liita sulgemislausete sõnumid samasse võrguringlusse
- Toetab mahupiirangu dünaamilist muutmist tööajal (`resize`) ning nullmahuga keelatud režiimi

## Liidese kirjeldus

### Konstrueerimine ja mahupiirangu päringud

- `Lru(capacity)`: konstrueerib puhvri maksimaalse kirjete arvu järgi; mittepositiivne mahupiirang lülitab puhvri käitumise automaatselt välja
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: mahupiirangu pärimine või dünaamiline vähendamine; limiidi ületamisel tagastatakse kõrvaldatud kirjete loend LRU-järjekorras

### Lugemis-, kirjutamis- ja kõrvaldamistoimingud

- `get(key)` / `peek(key)` / `contains(key)`: kirje otsimine; ainult `get` uuendab hiljutiseima kasutuse järjekorda
- `peek_mru()` / `peek_lru()`: esimese ja viimase kirje vaatamine järjekorda muutmata
- `iter()`: võtme-väärtuse paaride läbimine hiljutiseimast kõige kauem kasutamata kirjeni
- `put(key, val)` / `get_or_insert(key, init)`: kirjutamine või laisk-initsialiseerimine; mahupiirangu täitumisel tagastatakse kõrvaldatud vana võtme-väärtuse paar
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: täpne kõrvaldamine, üksiku kirje kustutamine või sisemise salvestuse lähtestamine

Lähtekood ja testid asuvad aadressil [lru](https://atomgit.com/anydb/api/tree/main/lru).
