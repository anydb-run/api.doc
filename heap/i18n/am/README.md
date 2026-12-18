# heap

በሙሉ በሞንቢት የተገጠመ አጠቃላይ ሁለታዊ ትንሹ ሁፕ እና የመዳብቅ ትንሹ ሁፕ መግነጢያ፣ ዜሮ የውጭ ጣፋጮች፣ Native፣ Wasm-GC፣ Wasm እና JS ግብዐቶችን በአንድ ጊዜ ያጸድቃል።

`MinHeap` ቀላል ግምገማ-መስመር እና በመስመራዊ ጊዜ የፍሉድ ሁፕ ሥጋገር ይሰጣል፤ `IndexedHeap` ዘመን እና ጊዜ-ግብታ ማረጋገጫ ያሉት `Handle` በመጠቀም ለሕድህድ ነገሮች በሎጋሪዝሚክ ጊዜ ማስወጣት እና ግምገማ-ሞላጎ ይደግፋል፣ ለአሲንክሮነስ ጊዜ-ቆጣሪ ግምገማ-ቀረጽ እና ግንኙነት ፍርቃን ግዕዝቶ ይመላማሻል።

## የመጠቀም ምሳሌ

በ `moon.pkg` ውስጥ ያስገባ፦

```moonbit
import {
  "anydb/api/heap",
}
```

የመደበር ትንሹ ሁፕ እና በእግላት ማስወጣት/ማስተካከል የሚቻለ የመዳብቅ ትንሹ ሁፕ መጠቀም፦

```moonbit
// በመስመራዊ ጊዜ በወቅቱ ሁፕ ሥጋገር እና ትንሹን ነገር መውጣት
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// `IndexedHeap` በመጠቀም በማንኛውም ጊዜ የሚሰረዝ ወይም ግምገማው የሚስተካከል የግብዐት ቁልፎችን ግዕዝቶ
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## ማጣጦጦ እና ገጣ-ገብጥ

- መቀዘቆ እና መፍጣት ቅጥ-ሽገርን በመጠቀም ለእያንዳንዱ ምላሽ ሥጋ-ሞላጎ ጊዜን ይቀንሳል
- `IndexedHeap` በጥረት-መረብ ተመጣጣፊ ንዝ-ገጣን በመጠቀም ነገሮች ሲወጡ ቅድመ-ዓላማዎችን በፍጥነት ያጸጋግራል ለ GC መውሰድ
- `Handle` ንዝ-መጠና ጊዜ-ግብታ እና ነጻ-ጊዜ-ግብታን ይዘራል፣ ለተሰረዙ ወይም ለተጸጉ ቁልፎች አዳዲስ የተጻረዙ ነገሮችን በሳጋን መሥራትን ይከላከላል

## ግንኙነት-ግዕዝቶ

### አጠቃላይ ትንሹ ሁፕ

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`፦ በ `Compare` ወይም በየራሱ መግባት-ግጥማት ባዶ ሁፕ መገጥ።
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`፦ በመስመራዊ ጊዜ ሁፕ ሥጋገር
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`፦ ወደ ሁፕ መግባት፣ ከሁፕ መውጣት እና አንድ-ጊዜ መቀዘቆ ጫፍ-ገብነት ምላሽ

### የመዳብቅ ትንሹ ሁፕ

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`፦ የመዳብቅ ትንሹ ሁፕ መገጥ።
- `push(val)`፦ ነገርን ማስገባት እና ለመፈለግ የሚጠቅም ውጥ-ገብ `Handle` መመልስ
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`፦ ትንሹን ገብነት መፈለግ ወይም መውጣት
- `remove(handle)` / `update(handle, val)`፦ በቁልፍ በሎጋሪዝሚክ ጊዜ ነጥብን ማስወጣት ወይም ማስተካከል እና ሁፕ-ግዕዝቶን መቀያየር፣ ቁልፉ ሲያጡ `None` መመልስ
- `length()` / `is_empty()` / `clear()`፦ ብዛት መፈለግ እና ሙሉ ጽህ-ጽሕ (የቀድሞ ቁልፎችን ማጥፋት)

ሥር-ህጻ እና ፈተናዎችን በ [heap](https://github.com/anydb-run/api/tree/main/heap) ላይ ይመልከቱ።
