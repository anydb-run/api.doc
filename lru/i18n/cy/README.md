# lru

Llyfrgell storfa LRU generig perfformiad uchel a weithredir yn gyfan gwbl yn MoonBit, sy’n cefnogi’r targedau Native a Wasm-GC ar yr un pryd.

Mae’n defnyddio dyluniad sy’n cyfuno trefniant mynegai statig â mynegaid cadwyn ddwyochrog a chadwyn ailgylchu slotiau gwag; ar ôl cynhesu, cwblheir darllen, ysgrifennu a threchu mewn amser cyson cyfartalog heb neilltuo gwrthrychau nod yn aml; wrth drechu cofnod, ei ddileu neu leihau capasiti, mae’n clirio cyfeiriadau allwedd-gwerth yn awtomatig fel bod y GC yn eu hailgylchu mewn pryd.

## Enghraifft o Ddefnydd

Mewnforiwch yn `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Creodd storfa â chapasiti sefydlog, dyrchafu ar daro ymholiad, a neilltuo slotiau trechu’n amlwg ymlaen llaw:

```moonbit
// Creu storfa â chapasiti uchaf ac ysgrifennu pâr allwedd-gwerth
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Bydd darlleniad sy’n taro yn ei symud i’r pen a ddefnyddiwyd ddiweddaraf, tra bo peek yn cadw’r drefn wreiddiol
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Cyn ysgrifennu eitem newydd, gellir trechu’r cofnod hiraf heb ei ddefnyddio ymlaen llaw i gyfuno costau glanhau allanol
let pre_evict = cache.evict_if_full()
```

## Dyluniad a Pherfformiad

- Ar y lefel isaf, defnyddir mynegai cyfanrif yn lle pwyntwyr pentwr i gynnal y gadwyn ddwyochrog, gan leihau pwysau sganio’r GC a gwella lleoledd y storfa
- Mae cadwyn y slotiau gwag yn cydweithio â’r mynegai `Map[K, Int]`, fel bod `get`, `put` a `remove` i gyd yn gymhlethdod amser cyson
- Mae’n darparu `evict_if_full()` a `pop_lru()`, sy’n caniatáu i haenau uwch (fel storfa datganiadau rhag-grynhoi PostgreSQL) gyfuno negeseuon cau datganiadau yn yr un daith rhwydwaith pan fydd trechu’n digwydd
- Mae’n cefnogi addasu capasiti’n ddeinamig adeg rhedeg (`resize`) a modd analluogi â chapasiti sero

## Esboniad o’r Rhyngwyneb

### Adeiladu a Holi Capasiti

- `Lru(capacity)`: adeiladu storfa yn ôl nifer fwyaf yr eitemau; mae capasiti nad yw’n bositif yn analluogi ymddygiad y storfa yn awtomatig
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: holi neu leihau capasiti’n ddeinamig; pan fydd yn fwy na’r uchafswm, dychwelir rhestr o eitemau a ddygwyd allan yn nhrefn LRU

### Gweithrediadau Darllen, Ysgrifennu a Threchu

- `get(key)` / `peek(key)` / `contains(key)`: chwilio am eitem; dim ond `get` sy’n diweddaru’r drefn defnydd diweddaraf
- `peek_mru()` / `peek_lru()`: gweld yr eitemau pen a thraed heb newid y drefn
- `iter()`: trawsystemu parau allwedd-gwerth yn nhrefn o’r defnyddiwyd ddiweddaraf i’r hiraf heb ei ddefnyddio
- `put(key, val)` / `get_or_insert(key, init)`: ysgrifennu neu gychwyn yn ddiweddarach; pan fydd y capasiti’n llawn, dychwelir yr hen bâr allwedd-gwerth a ddygwyd allan
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: trechu’n fanwl, dileu un eitem, neu ailosod y storfa fewnol

Gwelir y cod ffynhonnell a’r profion yn [lru](https://atomgit.com/anydb/api/tree/main/lru).
