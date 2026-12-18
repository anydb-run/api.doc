# lru

Isang high-performance na generic na LRU cache library na buong ipinatupad sa MoonBit, na sumusuporta sa parehong Native at Wasm-GC target.

Gumagamit ito ng static index array na sinamahan ng mga index ng doubly linked list at isang free-slot recycling linked list. Pagkatapos ng warm-up, ang mga operasyon sa pagbasa, pagsulat, at pag-evict ay nakakumpleto sa amortized constant time nang walang madalas na pag-allocate ng node object; kapag na-evict, na-delete, o nabawasan ang mga entry, awtomatikong nililinis ang mga reference sa key at value para ma-recycle agad ng GC.

## Halimbawa ng paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Gumawa ng fixed-capacity cache, i-query para mag-promote ng hit, at tahasang mag-reserve ng eviction slots:

```moonbit
// Gumawa ng cache na may maximum capacity at magsulat ng key-value pair
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Ang read hit ay ililipat ito sa MRU end; pinapanatili naman ng peek ang orihinal na order
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Bago magsulat ng bagong item, maaaring i-evict muna ang pinakamatagal nang hindi ginamit para pagsamahin ang external cleanup cost
let pre_evict = cache.evict_if_full()
```

## Disenyo at performance

- Sa lower layer, ginagamit ang integer index sa halip na heap pointer para pamahalaan ang doubly linked list, na nagpapababa ng GC scan pressure at nagpapabuti sa cache locality
- Ang free-slot linked list at ang `Map[K, Int]` index, kapag pinagsama, ay nagpapagawa ng constant time complexity sa `get`, `put`, at `remove`
- Nagbibigay ng `evict_if_full()` at `pop_lru()`, na nagpapahintulot sa upper layer (tulad ng PostgreSQL precompiled statement cache) na i-sync at i-merge ang close statement message sa iisang network round trip kapag nagaganap ang eviction
- Sinusuportahan ang dynamic na pag-adjust ng kapasidad sa runtime (`resize`) at zero-capacity disabled mode

## Paliwanag sa interface

### Konstruksyon at pagsusuri ng kapasidad

- `Lru(capacity)`: Gumagawa ng cache batay sa maximum na bilang ng entry; kung hindi positibo ang kapasidad, awtomatikong nadi-disable ang cache behavior
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Sinusuri o binabawasan nang dinamiko ang kapasidad; kapag lumampas ang upper limit, ibinabalik ang list ng na-evict na entry ayon sa LRU order

### Mga operasyon sa pagbasa, pagsulat, at eviction

- `get(key)` / `peek(key)` / `contains(key)`: Hinahanap ang entry; tanging ang `get` ang mag-a-update sa most-recently-used order
- `peek_mru()` / `peek_lru()`: Tinitingnan ang MRU at LRU entry nang hindi binabago ang order
- `iter()`: Ina-iterate ang mga key-value pair mula sa pinakabagong ginamit hanggang sa pinakamatagal nang hindi ginamit
- `put(key, val)` / `get_or_insert(key, init)`: Nagsusulat o nag-lazy-init; kapag puno na ang kapasidad, ibinabalik ang lumang key-value pair na na-evict
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Tiyak na eviction, pag-delete ng isang entry, o pag-reset ng internal storage

Ang source code at mga test ay makikita sa [lru](https://atomgit.com/anydb/api/tree/main/lru).
