# lru

Leabharlann LRU chumhachdach, choitcheann, a chaidh a chur an gnìomh ann am MoonBit a-mhàin, a tha a' toirt taic do bhuill-aidhearrachd Native agus Wasm-GC còmhla.

Bidh i a' cleachdadh clàr-innse statach còmhla ri h-àireamhan-suidheachaidh slabhraidh dhùbailte agus slabhraidh ath-chuairteachaidh airson slotan falamh. Às dèidh ro-theasachaidh, bidh leughadh, sgrìobhadh agus cur às uile a' ruighinn ùine chunbhalach air a' chuibheas, gun ghinteach tric airson nódan; nuair a thèid earrannan a chur às, a sguabadh às no an comas a lùghdachadh, glanaidh i iomraidhean air iuchraichean is luachan gu fèin-obrachail gus an urrainn don GC an cur às ann an deagh àm.

## Eisimpleir cleachdaidh

Cuir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Cruthaich cache le comas stèidhichte, leasaich buannachdan bho thachartasan, agus glèidh slotan cur às gu follaiseach:

```moonbit
// Cruthaich cache le uachdar comais agus sgrìobh iuchair is luach a-steach
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Nuair a thèid leughadh a bhuannachd, gluaisidh e e gu ceann an fheadhainn as ùire; cha bheir `peek` buaidh air an òrdugh
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Mus tèid nì ùr a sgrìobhadh a-steach, faodar an nì as sine a chur às ro làimh gus cosgais glanadh a-muigh a chur còmhla
let pre_evict = cache.evict_if_full()
```

## Dealbhadh agus coileanadh

- Aig an ìre ìosal, bidh i a' cleachdadh àireamhan-suidheachaidh slàn-àireamhach an àite comharran-ùrlair gus an slabhraidh dhùbailte a chumail, a' lùghdachadh cuideam sgrùdaidh an GC agus a' leasachadh ionadailteachd a' cache.
- Le slabhraidh nan slotan falamh agus clàr-innse `Map[K, Int]`, bidh `get`, `put` agus `remove` uile aig ùine chunbhalach.
- Solàraichidh i `evict_if_full()` agus `pop_lru()`, a' leigeil le sreathan àrda (leithid cache briathran ro-ullichte PostgreSQL) na teachdaireachdan briathran dùinte a chur còmhla ris an aon turas lìonraidh nuair a thachras cur às.
- Tha i a' toirt taic do chomas atharrachadh gu dinimigeach aig àm ruith (`resize`) agus do mhodh dì-ghnìomhachaidh le comas neoni.

## Mìneachadh air na h-eadar-aghaidhean

### Cruthachadh agus ceasnachadh comais

- `Lru(capacity)`: Cruthaich cache a rèir an àireimh as motha de dh'earrannan; ma tha an comas neo-àrdachail, cuiridh i giùlan a' cache às gu fèin-obrachail.
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Ceasaich no lùghdaich an comas gu dinimigeach; ma thèid an uachdar a dhol seachad, thoir seachad liosta de na h-earrannan a chaidh a chur às a rèir òrdugh LRU.

### Obrachaidhean leughaidh, sgrìobhaidh agus cur às

- `get(key)` / `peek(key)` / `contains(key)`: Lorg earrann; chan atharraich ach `get` an òrdugh as ùire.
- `peek_mru()` / `peek_lru()`: Coimhead air an earrann aig a' cheann agus aig an deireadh gun an òrdugh atharrachadh.
- `iter()`: Siubhail tro na h-iuchraichean is luachan bho na h-earrannan as ùire chun na h-earrannan as sine.
- `put(key, val)` / `get_or_insert(key, init)`: Sgrìobh a-steach no cuir air bhog gu dàil; nuair a bhios an cache làn, thoir seachad an t-iuchair is luach seann a chaidh a chur às.
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Cur às gu mionaideach, sguab às earrann aon-fhighe no ath-shuidhich an stòras a-staigh.

Faic [lru](https://atomgit.com/anydb/api/tree/main/lru) airson an còd tùsail agus na deuchainnean.
