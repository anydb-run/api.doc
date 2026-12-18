# lru

Maktaba ya jeneriki ya LRU yenye utendaji wa juu iliyotekelezwa kwa MoonBit pekee, ikiiunga mkono malengo ya Native na Wasm-GC kwa wakati mmoja.

Inatumia usanifu wa mfululizo wa fahirisi tuli uliounganishwa na fahirisi za mnyororo uliochambuliwa pande mbili pamoja na mnyororo wa urejeshaji wa nafasi zisizotumiwa; baada ya kupashwa, uandikaji, uwasilaji na uondoaji vyote hukamilika kwa muda thabiti wa wastani bila kugawia mara kwa mara vitu vya nodi; wakati wa kuondoa vipengele, kufuta au kupunguza ukubwa, marejeo ya ufunguo na thamani hutolewa moja kwa moja ili GC iweze kuyarejesha kwa wakati.

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Unda kachio yenye ukubwa uliowekwa, boresha uwezekano wa kukutana na data, na hataweka nafasi za uondoaji kwa makusudi:

```moonbit
// Unda kachio yenye kikomo cha ukubwa na uweke jozi za ufunguo na thamani
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Uwasilaji unaokutana na data huhamisha kipengele kwenye upande uliotumiwa hivi karibuni, huku `peek` ikihifadhi mpangilio wa awali
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Kabla ya kuweka kipengele kipya, unaweza kuondoa mapema kipengele kilichotumiwa zamani zaidi ili kuunganisha gharama za usafishaji wa nje
let pre_evict = cache.evict_if_full()
```

## Muundo na utendaji

- Kiwango cha chini hutumia fahirisi za nambari kamili badala ya viashiria vya heap kudumisha mnyororo uliochambuliwa pande mbili, hivyo kupunguza mzigo wa ukaguzi wa GC na kuboresha ulimwengu wa ndani wa kachio
- Mnyororo wa nafasi zisizotumiwa pamoja na fahirisi ya `Map[K, Int]` hufanya `get`, `put` na `remove` ziwe na uwezo wa muda thabiti
- Inatoa `evict_if_full()` na `pop_lru()`, ikiruhusu tabaka la juu (kama vile kachio ya maneno yaliyotayarishwa mapema ya PostgreSQL) kuunganisha ujumbe wa maneno yaliyofungwa katika safari moja ya mtandao wakati wa uondoaji
- Inaaunga mkono kubadilisha ukubwa dinamikali wakati wa uendeshaji (`resize`) na hali ya kuzima ya ukubwa sifuri

## Maelezo ya kiolesura

### Uundaji na uchunguzi wa ukubwa

- `Lru(capacity)`: Huunda kachio kulingana na idadi ya juu ya vipengele; ukubwa usio chanya huzima tabia ya kachio moja kwa moja
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Huchunguza au kupunguza ukubwa dinamikali; ukikidhi kikomo, hurejesha orodha ya vipengele vilivyondolewa kwa mpangilio wa LRU

### Shughuli za kusoma, kuandika na kuondoa

- `get(key)` / `peek(key)` / `contains(key)`: Hutafuta vipengele; `get` pekee ndiyo inayosasisha mpangilio wa matumizi ya hivi karibuni
- `peek_mru()` / `peek_lru()`: Huchungulia vipengele vya mwanzo na mwisho bila kubadilisha mpangilio
- `iter()`: Hupitia jozi za ufunguo na thamani kwa mpangilio kutoka kile kilichotumiwa hivi karibuni hadi kile kilichotumiwa zamani zaidi
- `put(key, val)` / `get_or_insert(key, init)`: Huandika au kuanzisha kwa kuchelewa; ukubwa ukijaa, hurejesha jozi ya zamani ya ufunguo na thamani iliyondolewa
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Huondoa kwa usahihi, hufuta kipengele kimoja au hurekebisha hifadhi ya ndani

Msimbo chanzo na majaribio vipo katika [lru](https://atomgit.com/anydb/api/tree/main/lru).
