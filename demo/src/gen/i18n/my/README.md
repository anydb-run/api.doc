# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) မှ နမူနာအက်ပ်အတွက် အလိုအလျောက်ဖန်တီးထားသော RPC လမ်းကြောင်းဖြန့်ဝေမှုနှင့် ပါရာမီတာအင်ကုဒ်/ဒီကုဒ်ပြုလုပ်သည့် ဆက်စပ်ပက်ကေ့ချ်ဖြစ်ပြီး လက်ဖြင့်မပြင်ပါနှင့်။

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) နှင့် [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) တို့ရှိ အသုံးပြုနိုင်သော async ဖန်ရှင်အားလုံးကို စုစည်းပေးပြီး တည်ငြိမ်သော ဖန်ရှင် ID ကိန်းသေများ၊ ဆာဗာအဆုံးသတ်အဒက်တာများနှင့် တစ်ချက်တည်းဖြင့် တပ်ဆင်နိုင်သည့် ဖန်ရှင်များကို ပံ့ပိုးပေးသည်။

## ပြန်လည်ဖန်တီးခြင်း

`demo/app/api` အောက်ရှိ အင်တာဖေ့စ်သတ်မှတ်ချက်များကို ပြင်ဆင်ပြီးနောက် ကုဒ်ဖန်တီးစက်ကို လည်ပတ်၍ ဤပက်ကေ့ချ်နှင့် ဖရန့်အင်ဒ်ကြေညာချက်များကို အသစ်ပြန်လည်ရေးသားပါ။

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## အင်တာဖေ့စ်တင်ပို့ချက်များ

- `mount(router, cfg?)`：`PUT /todo` နှင့် `PUT /probe` လမ်းကြောင်းများကို `@srv.Router` တွင် တပ်ဆင်ပြီး ရိုက်တာကို ပြန်ပေးသည်
- `todo_service(cfg?)` / `probe_service(cfg?)`：အသီးသီးသော အုပ်စုနှင့်သက်ဆိုင်သည့် `@core.RpcService` အင်စတန်စ်များကို ဖန်တီးသည်
- `TodoHandler` / `ProbeHandler`：`@core.RpcHandler` ကို အကောင်အထည်ဖော်ထားသော တည်ငြိမ်ဖြန့်ဝေသည့် အမျိုးအစားများ
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`：ရှေးရှုခင်းဖန်ရှင်တစ်ခုစီနှင့် သက်ဆိုင်သော `UInt32` ဖန်ရှင် ID ကိန်းသေများ
