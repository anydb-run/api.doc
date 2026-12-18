# crypto

MoonBit ဖြင့်သာ အကောင်အထည်ဖော်ထားသော ကြိုတင်ရေးဆိုင်ရာ မူလလုပ်ဆောင်ချက်များနှင့် ကျပန်းဘိုက်တ်တိုးချဲ့လိုင်ဘရာရီဖြစ်ပြီး Native နှင့် Wasm-GC ပစ်မှတ်နှစ်မျိုးစလုံးကို ထောက်ပံ့ကာ runtime အတွင်းပါဝင်သော ကြိုတင်ရေး binding များအပေါ် မှီခိုစရာမလိုပါ။

SHA-256၊ SHA-1၊ HMAC-SHA256၊ PBKDF2-HMAC-SHA256၊ MD5 နှင့် အချိန်သေချာစွာနှိုင်းယှဉ်မှုတို့ကို အပြည့်အဝ ထောက်ပံ့ပေးကာ PostgreSQL SCRAM-SHA-256 / MD5 အတည်ပြုမှုနှင့် digest encode လိုအပ်ချက်များကို ဖြည့်ဆည်းပေးပါသည်။ Native ဘက်တွင် ကျပန်းဘိုက်တ်များကို ပလက်ဖောင်းကြိုတင်ရေး interface မှတစ်ဆင့် စနစ် entropy အရင်းအမြစ်မှ ဖတ်ယူပြီး Cloudflare Workers ကဲ့သို့သော Wasm-GC host ပတ်ဝန်းကျင်များတွင်မူ hook မှတစ်ဆင့် host ၏ ကျပန်းအရင်းအမြစ်ကို ထည့်သွင်းနိုင်ပါသည်။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် ထည့်သွင်းပါ။

```moonbit
import {
  "anydb/api/crypto",
}
```

သတင်းအချက်အလက် digest ကို တွက်ချက်ခြင်း၊ key ဆင့်ပွားခြင်းနှင့် အချိန်သေချာစွာ စစ်ဆေးခြင်းတို့ကို လုပ်ဆောင်ပါ။

```moonbit
// SHA-256 နှင့် HMAC-SHA256 digest များကို တွက်ချက်ပါ
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 စည်းမျဉ်းများအရ PBKDF2 key ဆင့်ပွားမှုကို လုပ်ဆောင်ပါ
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// အချိန်ဆိုင်ရာ side-channel တိုက်ခိုက်မှုများကို ရှောင်ရှားရန် အချိန်သေချာစွာ နှိုင်းယှဉ်ပါ
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

လည်ပတ်စနစ်၏ ကျပန်းဒေတာစက်မရှိသော ပတ်ဝန်းကျင်များတွင် (ဥပမာ Cloudflare Workers) စတင်လည်ပတ်ချိန်၌ host ၏ ကျပန်းအရင်းအမြစ်ကို မှတ်ပုံတင်ပါ။

```moonbit
// host မှ ပံ့ပိုးပေးသော ကြိုတင်ရေးအဆင့် ကျပန်းဘိုက်တ်ဖန်တီးသည်ကို ထည့်သွင်းပါ
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Interface ရှင်းလင်းချက်

### Digest နှင့် အတည်ပြုမှု Algorithm များ

- `sha256(data)` / `sha256_hex(data)`：SHA-256 ၏ မူလဘိုက်တ် သို့မဟုတ် hexadecimal string ကို တွက်ချက်ပါ
- `sha1(data)` / `sha1_hex(data)`：SHA-1 ၏ မူလဘိုက်တ် သို့မဟုတ် hexadecimal string ကို တွက်ချက်ပါ (ဥပမာ script digest စစ်ဆေးမှုနှင့် handshake တွက်ချက်မှုများ)
- `hmac_sha256(key, msg)`：HMAC-SHA256 message authentication code ကို တွက်ချက်ပါ
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：PBKDF2-HMAC-SHA256 ဆင့်ပွား key ကို တွက်ချက်ပါ
- `md5(data)` / `md5_hex(data)`：PostgreSQL ၏ ရိုးရာ MD5 အတည်ပြုမှုအတွက် MD5 digest ကို တွက်ချက်ပါ
- `constant_time_eq(a, b)`：အလျားတူ byte slice များကို အချိန်သေချာစွာ နှိုင်းယှဉ်ပါ

### Encode နှင့် ဘေးကင်းသော ကျပန်းဒေတာ

- `hex_encode(data)` / `hex_decode(str)`：အက္ခရာသေး hexadecimal encode နှင့် အလျားတန်းညီသော ASCII hexadecimal ကို တိကျစွာ decode ခြင်းတို့ဖြစ်ပြီး ပုံစံမမှန်ပါက `CryptoError` ကို ထုတ်ပြန်ပါ
- `base64_encode(data)` / `base64_decode(str)`：စံ Base64 encode နှင့် decode လုပ်ခြင်းဖြစ်ပြီး ပုံစံမှားယွင်းပါက `CryptoError` ကို ထုတ်ပြန်ပါ
- `base64url_encode(data)` / `base64url_decode(str)`：padding မပါသော URL-ဘေးကင်း Base64 (RFC 4648) encode နှင့် decode လုပ်ခြင်းဖြစ်ပြီး နောက်ဆုံး bit များကို စစ်ဆေးကာ မှန်ကန်မှုမရှိသော input များတွင် `CryptoError` ကို ထုတ်ပြန်ပါ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：လုံခြုံသော random byte များကို ရယူခြင်း၊ ကိုယ်ပိုင် random source hook ကို မှတ်ပုံတင်ခြင်းနှင့် လက်ရှိ environment တွင် အသုံးပြုနိုင်သည့် CSPRNG ရှိမရှိ စစ်ဆေးခြင်း

ကုဒ်မူလနှင့် unit test များကို [crypto](https://github.com/anydb-run/api/tree/main/crypto) တွင် တွေ့နိုင်သည်။
