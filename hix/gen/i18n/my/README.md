# hix/gen

`hix` RPC code generator ဖြစ်ပြီး ဆာဗာဘက် API source code မှ MoonBit route dispatch code နှင့် ရှေ့ဘက် JS/TS call stub များကို အလိုက်အလျင် ထုတ်လုပ်ပေးသည်။

သတ်မှတ် directory တစ်ခုအောက်ရှိ MoonBit `pub async fn` interface များနှင့် `#icode._` data type များကို scan လုပ်ပြီး တည်ငြိမ်သော numeric function ID များကို အလိုက်အလျင် assign လုပ်ကာ persist လုပ်သည် (ဖျက်ပြီး function placeholder များကို ထိန်းသိမ်းသည်)၊ တစ်ပြိုင်နက် `icode` encoder/decoder များ၊ ဆာဗာဘက် `RpcHandler` adapter နှင့် ရှေ့ဘက် type declaration များကို ထုတ်လုပ်ပေးသည်။

ဆာဗာဘက် runtime ကို [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) တွင်၊ protocol definition ကို [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) တွင် ကြည့်ရှုနိုင်ပါသည်။

## လည်ပတ်နည်း

ဤ tool သည် Native target တွင်သာ build လုပ်၍ run လုပ်ပြီး command line parameters ဖြင့် scan directory နှင့် output path များကို သတ်မှတ်-

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

အသုံးများသော command line parameters များ၏ အဓိပ္ပာယ်ဖွင့်ဆိုချက်-

- `--api <dir>`- scan လုပ်ရန် API group root directory၊ default မှာ `api`
- `--gen <dir>`- ထုတ်လုပ်မည့် MoonBit dispatch code output directory၊ default မှာ `gen`
- `--js <dir>`- ထုတ်လုပ်မည့် JS နှင့် `.d.ts` client code directory၊ default မှာ `web/ui`
- `--pkg-prefix <mod/path>`- API group package ၏ ပြည့်စုံသော module prefix (လိုအပ်သည်၊ ဥပမာ `anydb/api/demo/app/api`)
- `--write-pkg`- `<gen>/moon.pkg` ကို အတိအကျ overwrite လုပ်သည် (default မှာ ဤ file မရှိသေးလျှင်သာ ဖန်တီးသည်)
- `-h` / `--help`- command line အသုံးပြုနည်း ကို ပြသသည်

## scan သဘောတရားနှင့် ထုတ်လုပ်ရယူမှုများ

### လှူရှာတွေ့ရှိသော parameter role များ

generator သည် `pub async fn` ၏ parameter type များအပေါ်အခြားခံ၍ runtime context ကို inject လုပ် သို့မဟုတ် online parameter များကို decode လုပ်-

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`- request context နှင့် response header/Cookie write handle များကို inject လုပ်သည် (`SetCookie` သို့မဟုတ် `SetHeader` ကို declare လျှင် `writes_head: true` ဟု အလိုက်အလျင် mark လုပ်သည်)
- `@core.StreamTx[T]`- function ကို streaming endpoint (`is_stream: true`) ဟု mark လုပ်ပြီး streaming sender ဖြင့် wrap လုပ်သည်
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`- လိုအပ်ချက်အရ async extractor များကို inject လုပ်ပြီး ရှေ့ဘက် authentication သို့မဟုတ် captcha binding ကို ထုတ်လုပ်ပေးသည်
- အခြား usual parameter များ- online input parameter အဖြစ် handle လုပ်ပြီး ကိုက်ညီသော `icode` decoder ကို ထုတ်လုပ်ပေးသည်

### ထုတ်လုပ်ထားသော file များ၏ ဖော်ပြချက်

- `<api>/<group>/*.icode.mbt`- API source code တွင် `#icode._` ဟု mark လုပ်ထားသော type များအတွက် encoder/decoder ထုတ်လုပ်ပေးသည်
- `<gen>/func.mbt`- `FUNC_<GROUP>_<FUNC>` constant mapping နှင့် `// removed: ...` historical placeholder comments များကို persist လုပ်သည်
- `<gen>/<group>.mbt` နှင့် `<gen>/<group>.icode.mbt`- တစ်ခုချင်း group ၏ `RpcHandler` implementation၊ service constructor နှင့် multi-parameter decoder များ
- `<gen>/mount.mbt` နှင့် `<gen>/moon.pkg`- `PUT /<group>` route များအားလုံးကို တစ်ကြိမ် mount လုပ်သော `mount` function နှင့် package dependency list
- `<js>/<Group>.hix/api.js` နှင့် `api.d.ts`- group အလိုက် ထုတ်လုပ်ပေးသော ရှေ့ဘက် `icode` encoding/decoding နှင့် call interface
