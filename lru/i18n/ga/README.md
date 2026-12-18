# lru

Leabharlann LRU ghinearálaithe ard-fheidhmíochta curtha i bhfeidhm go hiomlán in MoonBit, ag tacú le cuspóirí Native agus Wasm-GC araon.

Úsáidtear dearadh ar bhun earráid innéacs staitiseach, comharthaí liosta dhá-chlao agus liosta athchúrsaithe do shuíomhanna fholamh. Tar éis an réamh-théimh, déantar léitheoireacht, scríbhneoireacht agus díothú laistigh de chostas tairiseach meánaithe, gan leithdháileadh minic ar oibiachtaí nód; nuair a dhíothaítear nó a scriostar eilimintí, nó nuair a laghdaítear an toise, folmhaítear tagairtí eochair-luach go huathoibríoch chun ligean don GC iad a athchúrsú go tráthúil.

## Sampla úsáide

Tabhair isteach é in `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Cruthaigh cuimhneachán le toise shocraithe, feabhsú bua léitheoireachta agus suíomhanna díothaithe ar leataobh go sainráite:

```moonbit
// Cruthaigh cuimhneachán le teorainn toise agus scríobh cúplaí eochair-luach isteach
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Nuair a bhuaileann léitheoireacht, glantar í go dtí an deireadh níos úire; ní athraíonn `peek` an t-ord
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Sula scríobhtar eilimint nua, féadfar an eilimint is sine gan úsáid a dhíothú roimh ré chun costais glantacháin sheachtraigh a chomhtháthú
let pre_evict = cache.evict_if_full()
```

## Dearadh agus feidhmíocht

- Ag an leibhéal íochtarach, úsáidtear comharthaí slánuimhreacha in ionad phointéirí staca chun an liosta dhá-chlao a choinneáil, rud a laghdaíonn brú scanadh an GC agus a fheabhsaíonn áitiúlacht na cuimhneacháin
- Trí chomhar idir liosta suíomhanna fholamh agus an t-innéacs `Map[K, Int]`, bíonn `get`, `put` agus `remove` ar fad ar chostas tairiseach
- Soláthraítear `evict_if_full()` agus `pop_lru()`, rud a ligeann don leibhéal uachtair (mar shampla, cuimhneachán abairtí réamhchomhdhéanta PostgreSQL) teachtaireachtaí abairtí dúnta a chomhtháthú san aon turas líonra amháin agus díothú ag tarlú
- Tacaítear le toise a choigeartú go dinimiciúil ag an am rite (`resize`) agus le modh múchta nuair is éard atá sa toise ná nialas

## Sonraíocht an chomhéadain

### Tógáil agus fiosrú toise

- `Lru(capacity)`: Cruthaigh cuimhneachán de réir an uasmhéid eilimintí; má tá an toise neamh-dheimhneach, múchfar feidhm na cuimhneacháin go huathoibríoch
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Fiosraigh nó laghdaigh an toise go dinimiciúil; má sháraítear an teorainn, seol liosta de na heilimintí a díothaíodh de réir ord LRU

### Oibríochtaí léitheoireachta, scríbhneoireachta agus díothaithe

- `get(key)` / `peek(key)` / `contains(key)`: Cuardaigh eilimint; ní nuashonraíonn ach `get` an t-ord úsáide is déanaí
- `peek_mru()` / `peek_lru()`: Féach ar an eilimint ag an mbarr agus ag an mbun gan an t-ord a athrú
- `iter()`: Trasnigh na cúplaí eochair-luach ón gceann is úire go dtí an ceann is sine gan úsáid
- `put(key, val)` / `get_or_insert(key, init)`: Scríobh isteach nó déan tosú mall; nuair a bhíonn an cuimhneachán lán, seol an seaneilimint a díothaíodh ar ais
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Díothaigh go beacht, scrios eilimint aonair nó athshocraigh an stóras inmheánach

Feictear an foinse agus na tástálacha in [lru](https://atomgit.com/anydb/api/tree/main/lru).
