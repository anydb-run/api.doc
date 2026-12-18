# heap

ပြင်ပမှီခိုမှု လုံးဝမပါဘဲ မွန်းဘစ်တ့်အားဖြင့်သာ တည်ဆောက်ထားသော ယေဘုယျ binary min-heap နှင့် indexed min-heap library ဖြစ်ပြီး Native၊ Wasm-GC၊ Wasm နှင့် JS target များကို တစ်ပြိုင်နက်တည်း ပံ့ပိုးပေးသည်။

`MinHeap` သည် ပေါ့ပါးသော priority queue နှင့် linear-time Floyd heap construction ကို ပံ့ပိုးပေးပြီး၊ `IndexedHeap` သည် generation နှင့် epoch validation ပါဝင်သော `Handle` မှတစ်ဆင့် မည်သည့် element မဆိုကို logarithmic-time ဖြင့် delete လုပ်နိုင်ပြီး priority ကို update လုပ်နိုင်သဖြင့် asynchronous timer scheduling နှင့် connection idle eviction တို့အတွက် သင့်လျော်သည်။

## အသုံးပြုနမူနာ

`moon.pkg` တွင် import လုပ်ပါ:

```moonbit
import {
  "anydb/api/heap",
}
```

သာမန် min-heap နှင့် dynamic deletion/Modification ပြုလုပ်နိုင်သော indexed min-heap ကို အသုံးပြုခြင်း:

```moonbit
// Linear-time in-place heapify ပြုလုပ်ပြီး အသေးငယ်ဆုံး element ကို pop လုပ်သည်
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// IndexedHeap အသုံးပြု၍ အချိန်မရွေး cancel လုပ်နိုင်သော သို့မဟုတ် priority ပြောင်းလဲနိုင်သော task handles များကို စီမံသည်
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## ဒီဇိုင်းနှင့် လုပ်ဆောင်ချက်များ

- Sift-down နှင့် sift-up တို့တွင် hole-moving နည်းလမ်းကို အသုံးပြုထားသဖြင့် exchange တစ်ကြိမ်စီအတွက် array write-back အကြိမ်ရေကို လျှော့ချပေးသည်။
- `IndexedHeap` သည် free-slot stack မှတစ်ဆင့် internal storage ကို ပြန်လည်အသုံးပြုပြီး element ကို remove လုပ်သည့်အခါ reference များကို ချက်ချင်း clear ဖြင့် GC က collect လုပ်နိုင်စေသည်။
- `Handle` တွင် slot generation နှင့် zeroing epoch ကို ပါဝင်စွာ သဘင်ပြထားသဖြင့် delete သို့မဟုတ် clear ပြီးသား handle များက new entry များကို မှားယွင်းစွာ operate လုပ်မိခြင်းမှ ကာကွယ်ပေးသည်။

## API ရှင်းလင်းချက်

### ယေဘုယျ Min-Heap

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: `Compare` သို့မဟုတ် custom comparator ဖြင့် empty heap ကို ဖန်တီးသည်
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: Linear-time ဖြင့် heap ကို တည်ဆောက်သည်
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: heap သို့ push လုပ်ခြင်း၊ heap မှ pop လုပ်ခြင်းနှင့် တစ်ကြိမ်သာ sift-down ပြီး heap top ကို replace လုပ်ခြင်းတို့ ဖြစ်သည်

### အညွှန်းတင်နိုင်သော Min-Heap

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: Indexed min-heap ကို ဖန်တီးသည်
- `push(val)`: Element ကို insert လုပ်ပြီး ၎င်း၏ position ကို locate လုပ်ရန် အသုံးပြုနိုင်သော opaque `Handle` ကို ပြန်ပေးသည်
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: အသေးငယ်ဆုံး entry ကို query သို့မဟုတ် pop လုပ်ခြင်း
- `remove(handle)` / `update(handle, val)`: Handle အရ logarithmic-time ဖြင့် node ကို delete သို့မဟုတ် update လုပ်ပြီး heap order ကို ပြန်လည်စီစဉ်သည်၊ handle မသက်ရောက်တော့ပါက `None` ကို ပြန်ပေးသည်
- `length()` / `is_empty()` / `clear()`: အရေအတွက်ကို query လုပ်ခြင်းနှင့် clear/reset လုပ်ခြင်း (ယခင် handles များကို မသက်ရောက်စေသည်)

Source code နှင့် test များကို [heap](https://github.com/anydb-run/api/tree/main/heap) တွင် ပြသထားသည်။
