# lru

Visokoučinkovita generička LRU biblioteka za predmemoriranje, potpuno implementirana u MoonBitu, koja podržava ciljeve Native i Wasm-GC.

Koristi statički indeksni niz u kombinaciji s indeksima dvostruko povezane liste te listom slobodnih utora za ponovnu uporabu; nakon zagrijavanja čitanje, zapisivanje i izbacivanje obavljaju se u amortizirano konstantnom vremenu, bez učestalog dodjeljivanja objekata čvorova. Pri izbacivanju, brisanju ili smanjenju broja stavki automatski se oslobađaju reference na ključeve i vrijednosti kako bi ih GC mogao pravodobno prikupiti.

## Primjer uporabe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Stvoriti predmemoriranje s ograničenim kapacitetom, provjeriti pogotke te eksplicitno rezervirati utor za izbacivanje:

```moonbit
// Stvorite predmemoriranje s gornjom granicom kapaciteta i upišite parove ključ–vrijednost
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Čitanje koje pogađa premješta stavku na kraj nedavno korištenih, dok `peek` ostavlja redoslijed nepromijenjenim
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Prije upisa nove stavke možete unaprijed izbaciti najduže nekorištenu stavku kako biste objednili troškove vanjskog čišćenja
let pre_evict = cache.evict_if_full()
```

## Dizajn i performanse

- U pozadini se za održavanje dvostruko povezane liste umjesto heapovskih pokazivača koriste cjelobrojni indeksi, čime se smanjuje opterećenje skeniranja GC-a i poboljšava lokalnost predmemoriranja
- Lista slobodnih utora u kombinaciji s indeksom `Map[K, Int]` omogućuje da `get`, `put` i `remove` imaju konstantnu vremensku složenost
- Dostavljaju se `evict_if_full()` i `pop_lru()`, što višim slojevima (primjerice predmemoriranju unaprijed kompiliranih upita u PostgreSQLu) omogućuje da pri izbacivanju poruke o zatvaranju upita objedine s istim mrežnim odlaskom i povratom
- Podržava dinamičko prilagođavanje kapaciteta tijekom izvršavanja (`resize`) te način deaktiviranja s nultim kapacitetom

## Opis sučelja

### Izrada i provjera kapaciteta

- `Lru(capacity)`: Stvara predmemoriranje prema maksimalnom broju stavki; nepozitivan kapacitet automatski deaktivira predmemoriranje
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Provjeravaju kapacitet ili ga dinamički smanjuju; kada se prekorači gornja granica, vraća se popis izbačenih stavki prema LRU redoslijedu

### Operacije čitanja, zapisivanja i izbacivanja

- `get(key)` / `peek(key)` / `contains(key)`: Pronalaze stavku; samo `get` ažurira redoslijed nedavno korištenih stavki
- `peek_mru()` / `peek_lru()`: Prikazuju prvu odnosno posljednju stavku bez mijenjanja redoslijeda
- `iter()`: Prolazi kroz parove ključ–vrijednost od najnovije do najstarije korištene stavke
- `put(key, val)` / `get_or_insert(key, init)`: Upisuju stavku ili odgađaju njezinu inicijalizaciju; kada je kapacitet pun, vraćaju stari izbačeni par ključ–vrijednost
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Omogućuju precizno izbacivanje, brisanje pojedinačne stavke ili resetiranje unutarnje pohrane

Izvorni kod i testovi dostupni su na [lru](https://atomgit.com/anydb/api/tree/main/lru).
