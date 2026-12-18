# lb

MoonBit ብቻ የተሠራ የአገናኝ ስር ልኬት እና የአሃዝ ማጣመር አልጎሪዝም ቤተ-መጻጻፍ፣ ዜሮ ውጫዊ ገጣሚዎች፣ Native፣ Wasm-GC፣ Wasm እና JS ዓላማዎችን በአንድ ጊዜ ይደግፋል።

የጠጣር ክብደት ዙሪያ-ዙሪያ፣ እኩል ዕድል እና ክብደት ያለው ርግፅ ሽግግር፣ እንዲሁም ዲጆፕ ያለው የተቆራጨ የአሃዝ ማጣመር አልጎሪዝሞችን ያጣቃል፤ ከሲስተም ሰዓት ወይም ርግፅ ምንጭ ጋር አይጣመርም፣ ግድ-ቅድ አሳይቶ እና በርካታ መጋጠሚያዎች ላይ ማጠቀም ለመቻል ይረዳል።

## ም�

በ `moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/lb",
}
```

የኤክስፖነንሻል ባክኦፍ እና ውጭ ብክ ወጣ ሰርጅን ያዙግ፦

```moonbit
// የ attempt-ኛ ድጋሚ ግንኙነት መዘግየትን ያሰላል፣ በከፍተኛ ገደብ ይቀመጣል እና የመርገጥ ስትራቴጂ ይተገበራል
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// በክብደት መሠረት ለስላሳ ክብደት ያለው ዙር ተራ መርሐግብር ይፈጥራል
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// በቦታው ላይ የእጩ አንጓዎች ቁራጭ የሽንፈት ማስተላለፊያ ቅደም ተከተልን ያሰላል
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## አልጎሪዝሞችና ባህሪያት

- `Swrr` የሁሉም ኖዶች ክብደት እኩል በሚሆንበት ጊዜ በቋሚ ጊዜ የሚሠራውን የጠቋሚ ዙራዊ-አገልግሎት ፈጣን መንገድ ይከተላል፤ ክብደቶቹ እኩል ሳይሆኑ ለስላሳ ስርጭት ይጠብቃል፣ ከፍተኛ ክብደት ያላቸው ኖዶች ተከታታይ ፈንዳታዎችን እንዳይፈጥሩ ይከላከላል
- `Swrr::order_subset`፣ `uniform_shuffle` እና `weighted_shuffle` ሁሉም በኢንዴክስ ክልል ላይ የተመሠረተ በቦታው እንደገና ማደራጀትን ይደግፋሉ፣ ምንም ተጨማሪ የስላይስ መመደብ ሳይደረግ
- `Backoff::delay_ms` የላይኛውን ገደብ በቢት ኦፕሬሽን በመገደብ እና `Int64` ሂሳብ በመጠቀም የቢት ማንቀሳቀሻ ከመጠን በላይ መሞላትን ይከላከላል፤ `None`፣ `Full` እና `Equal` የጂተር ዘዴዎችን ይደግፋል

## የበይነገጽ ማብራሪያ

### የተቆራረጠ ኤክስፖነንሻል ባክኦፍ

- `Jitter`፦ የጂተር ሁነታ ኢኑም（`None`፣ `Full`፣ `Equal`）
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`፦ ውቅር ይፈጥራል እና የባክኦፍ ሚሊሰከንዶችን ያሰላል

### ለስላሳ ክብደት ያለው ራውንድ ሮቢን እና ሻፍል

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`፦ የመርሐግብር ሁኔታን ይፈጥራል እና ዳግም ያስጀምራል
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`፦ ቀጣዩን ኖድ ይመርጣል ወይም ለእጩ ቁራጩ የቅድሚያ ቅደም ተከተል ያሰናዳል
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`፦ ያለ መተካት እኩል ክብደት ያለው ሻፍል እና ክብደት ያለው ሻፍል

### የስህተት ዓይነቶች

- `LbError`፦ `InvalidBackoff` እና `InvalidWeights`ን ያካትታል፣ እንዲሁም `message()` ዘዴ ይሰጣል

የምንጭ ኮዱና ሙከራዎቹ [lb](https://github.com/anydb-run/api/tree/main/lb) ላይ ይገኛሉ።
