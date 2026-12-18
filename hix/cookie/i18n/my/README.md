# hix/cookie

အခြေအနေမသိသော စက်ပစ္စည်း Cookie (မူလအမည် `i`) ထုတ်ပေးခြင်း၊ အလိုအလျောက် သက်တမ်းတိုးခြင်းနှင့် အသုံးပြုသူအထောက်အထားကို အဆင့်မတူစွာ ဆွဲယူပေးသည့် middleware။

စက်ပစ္စည်း နှစ်မျိုးခွဲခြားရေးတစ်ခုစီသည် ဘိုက် 16 ပါသော cryptographic random number နှင့် ဘိုက် 3 ပါသော ထုတ်ပေးထားသည့် ရက်အရေအတွက်တို့ဖြင့် အက္ခရာ 26 ခုပါသော base64url စတရင်္ဂအဖြစ် ကုဒ်ဖွဲ့ထားသည်။ ပထမဆုံး ဝင်ရောက်သုံးစွဲချိန်တွင် `HttpOnly` သက်တမ်းရှည် Cookie ကို အလိုအလျောက် ပေးအပ်ပြီး၊ သက်တမ်းတိုးခြင်းကြားကာလ ရောက်ရှိပါက အလိုအလျောက် သက်တမ်းတိုးပြောင်းလဲပေးသည်။ ထို့ပြင် လိုအပ်သည့်အခါတွင်သာ အသုံးပြုသူ session ID ကို lazy load လုပ်နိုင်သည်။

အများသုံး suffix စာရင်းကို အခြေခံ၍ မှတ်ပုံတင်နိုင်သော ဒိုမိန်း eTLD+1 ကို အလိုအလျောက် ဆွဲယူကာ subdomain များကြားတွင် Cookie ကို မျှဝေလိုပါက [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) နှင့် အတူတကွ အသုံးပြုပါ။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် ယူဆောင်ပါ -

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

middleware ကို ချိန်ညှိပြီး RPC handler function တွင် စက်ပစ္စည်းနှင့် အသုံးပြုသူအထောက်အထားတို့ကို ဆွဲယူပါ -

```moonbit
// အသုံးပြုသူအထောက်အထား ရှာဖွေသည့် callback ပါဝင်သော middleware ကို တည်ဆောက်ပါ
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL ပြန်ပေးခြင်းသည် ဧည့်သည်ဖြစ်ကြောင်း ဖော်ပြပြီး၊ သုညမဟုတ်သော တန်ဖိုးသည် ဝင်ရောက်စနစ်တင်ထားပြီးသား အသုံးပြုသူ ID ဖြစ်သည်
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC handler function တွင် လိုအပ်သည့်အခါ ဆွဲယူပါ (တစ်ပတ်လျှင်တစ်ကြိမ်အတွင်း ရလဒ်များကို အလိုအလျောက် cache လုပ်ထားသည်)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## အင်တာဖေ့စ် ရှင်းလင်းချက်

### middleware နှင့် ဒိုမိန်းမူဝါဒ

- `CookieI()`：မူလစက်ပစ္စည်း Cookie middleware ကို တည်ဆောက်ပေးသည် (အမည် `"i"`၊ လက်ရှိဒိုမိန်းတစ်ခုတည်းအတွက်သာ၊ မူလသက်တမ်းတိုးခြင်း 12 ရက်)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`：အဆင့်မတူစွာ အသုံးပြုသူအထောက်အထား ဖြေရှင်းပေးသည့် callback ကို တည်ဆောက်ကာ attach လုပ်ပေးသည်။ နောက်တစ်ခုတွင် `@srv.Request` ကိုလည်း ထပ်ဆောင်း လက်ခံသည်
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`：Cookie အမည်၊ ဒိုမိန်းမူဝါဒ၊ `Secure` ဂုဏ်သတ္တိနှင့် `X-Forwarded-Host` ကို ယုံကြည်မယုံကြည်ဆိုသည့် ခြေရာခံကို ချိန်ညှိပါ
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`：သက်တမ်းတိုးခြင်းကြားကာလနှင့် နာရီအရင်းအမြစ်ကို သတ်မှတ်ပါ
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`：ရှိပြီးသား instance တစ်ခုအတွက် အဆင့်မတူစွာ အသုံးပြုသူအထောက်အထား ဖြေရှင်းပေးသည့် parser ကို သတ်မှတ်ခြင်း သို့မဟုတ် အစားထိုးပါ
- `CookieI::wrap(next)`：`@srv.Layer` ကို အကောင်အထည်ဖော်ပြီး စက်ပစ္စည်း နှစ်မျိုးခွဲခြားရေးနှင့် ရှာဖွေမှု callback တို့ကို request attribute ထဲသို့ ထည့်သွင်းကာ လိုအပ်သည့်အခါ `Set-Cookie` ကို ရေးသွင်းပေးသည်
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`：Host-Only၊ သတ်မှတ်ထားသော ဒိုမိန်း သို့မဟုတ် ကိုယ်ပိုင်ဖြေရှင်းမှုပါသော `Domain` မူဝါဒကို သတ်မှတ်ပေးသည်

### အထောက်အထား ဆွဲယူခြင်းနှင့် ဒေတာအမျိုးအစားများ

- `extract_device(ctx)`：လက်ရှိပတ်လျှပ်အတွင်းရှိ `DeviceId` ကို ဆွဲယူပေးသည်။ middleware ကို attach မလုပ်ထားပါက ယာယီအသစ်တစ်ခုကို ဖန်တီးပေးသည်
- `extract_guest_uid(ctx)`：ချိန်ညှိထားသော ရှာဖွေမှု callback ကို ခေါ်ဆိုကာ `GuestUid` ကို ဆွဲယူပေးသည် (ဝင်ရောက်စနစ်မတင်ထားပါက `0` ဖြစ်သည်)။ `extract_uid` နှင့် တစ်ပတ်လျှပ်အတွင်း cache ကို မျှဝေသည်
- `extract_uid(ctx)`：ဝင်ရောက်စနစ်တင်ထားပြီးသား အသုံးပြုသူ၏ `Uid` ကို ဆွဲယူပေးသည်။ ရှာဖွေမှုက `0` ပြန်ပေးပါက `NeedSignin` status error ကို ပစ်လွှတ်သည်
- `DeviceId`：`to_bytes()`၊ `to_base64()` (အက္ခရာ 22 ခုပါသော routing key)၊ `is_new()` နှင့် `is_renewed()` တို့ကို ပံ့ပိုးပေးသည်
- `Uid` / `GuestUid`：အသုံးပြုသူအထောက်အထား wrapper type များဖြစ်ပြီး `val()` ဖြင့် `UInt64` identifier ကို ရယူနိုင်သည်
- `CookieError`：ချိန်ညှိမှု စစ်ဆေးမှုအမှားများဖြစ်ပြီး `BadDomain`၊ `BadName` နှင့် `message()` တို့ ပါဝင်သည်

### ကုဒ်ဖွဲ့ခြင်းနှင့် ကိန်းသေ အကူအညီများ

- `b64url_encode(data)` / `b64url_decode(str)`：padding မပါသော base64url ကုဒ်ဖွဲ့ခြင်းနှင့် ဖြေဖွင့်ခြင်း
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：ဒိုမိန်း စံပြုပြင်ခြင်းနှင့် ဝါကျစည်းမျဉ်း စစ်ဆေးခြင်းအတွက် အကူအညီ function များ
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookie မူလအမည်၊ မူလသက်တမ်းတိုးခြင်း စက္ကန့်အရေအတွက်၊ စက်ပစ္စည်း နှစ်မျိုးခွဲခြားရေး၏ ဘိုက်အရေအတွက်နှင့် သက်တမ်းအမြင့်ဆုံး ကိန်းသေများ
