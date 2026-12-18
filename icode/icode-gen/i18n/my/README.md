# icode-gen

`anydb/icode` ၏ static code generation command-line tool ဖြစ်ပြီး၊ `moonbitlang/parser` ၏ official syntax parser ကို အခြေခံ၍ `#icode.*` external attribute များကို ခွဲခြမ်းစိတ်ဖြာကာ reflection လုံးဝမသုံးသော encode/decode code များကို ထုတ်လုပ်ပေးသည်။

## တပ်ဆင်ခြင်း

```bash
moon install anydb/icode/icode-gen
```

ပုံမှန်အားဖြင့် `~/.moon/bin/icode-gen` သို့ တပ်ဆင်ထားသည်။

## command-line အသုံးပြုနည်း

ပရောဂျက် root directory တွင် သို့မဟုတ် သတ်မှတ်ထားသော directory တွင် run ပါ-

```bash
# လက်ရှိ directory ကို scan ပြီး *.icode.mbt များကို ဖြစ်ပေါ်စေသည် သို့မဟုတ် update လုပ်သည်
icode-gen

# သတ်မှတ်ထားသော package သို့မဟုတ် file ကိုသာ scan ပါ
icode-gen src/model.mbt lib/

# ဖြစ်ပေါ်စေထားသော file များသည် အသစ်ဆုံးဖြစ်မဖြစ် စစ်ဆေးပါ (CI သို့ အသုံးချလျှင့်သင့်ပြီး အသက်သာလွန်ပါက non-zero exit code ပြန်ပေးသည်)
icode-gen --check
```

## configuration နှင့် annotation များ

`#icode.*` ကို အသုံးပြုသော package directory တွင် `moon.pkg` ကို configure လုပ်ပါ (two-stage external tool attribute သည် မူလကတည်းက warning သုညဖြစ်သဖြင့် compiler warning များကို suppress လုပ်စရာမလိုပါ)။

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` သည် package directory ၏ `moon.pkg` တွင်ရှိသော `@alias` ကို အလိုအလျောက်ဖတ်ရှုမည် (ပုံမှန်အားဖြင့် `@icode` ဖြစ်သည်။ `"anydb/icode/lib"` ကို alias မပါဘဲ တိုက်ရိုက် import ပြုလုပ်ပါက `@lib` ကို အသုံးပြုမည်)။

ထောက်ပံ့ထားသော type များနှင့် field annotation များ-

- `#icode._`：encoder နှင့် decoder နှစ်မျိုးလုံးကို တစ်ပြိုင်နက်ထုတ်လုပ်သည်။
- `#icode.encode` / `#icode.decode`：encode logic သို့မဟုတ် decode logic တစ်မျိုးတည်းကိုသာ ထုတ်လုပ်သည် (တစ်ခုတည်း သို့မဟုတ် နှစ်ခုတွဲ သတ်မှတ်နိုင်သည်)။
- `#icode.default` (struct သို့မဟုတ် tail field တွင် သတ်မှတ်သည့်အခါ)：ရှေးအကျရှိသော data များကို decode လုပ်စဉ် ပျောက်ဆုံးနေသော tail field များကို `Default::default()` အတိုင်း ဖြည့်စွက်ခွင့်ပြုသည်။
- `#icode.default(expr)` (field တစ်ခုတွင် သတ်မှတ်သည့်အခါ)：ပျောက်ဆုံးနေသော field ကို custom default expression ဖြင့် initialize လုပ်သည်။
- `#icode.skip`：ဤ field ၏ serialization နှင့် deserialization များကို skip လုပ်သည်။

## directory scan စည်းမျဉ်းများ

`icode-gen` သည် ပုံမှန် `.mbt` source code များကိုသာ process လုပ်ပြီး `*.icode.mbt`၊ `*_test.mbt` နှင့် `*_wbtest.mbt` များကို လွတ်လျှောက်သည်။ Scan လုပ်စဉ် အောက်ပါ build၊ dependency နှင့် hidden directory များကို အလိုအလျောက်လွတ်လျှောက်ပြီး dangling link များကြောင့် error ဖြစ်ပေါ်မည်မှာ ရှောင်ရှားရန် symbolic link များကို follow မလုပ်ပါ-

- `.` ဖြင့် စတင်သော directory အားလုံး (ဥပမာ- `.git`၊ `.mooncakes`၊ `.repos`၊ `.agents`)
- `_build`၊ `target`၊ `node_modules`၊ `doc`၊ `_tmpl` နှင့် `*.dSYM` debug symbol directory များ
