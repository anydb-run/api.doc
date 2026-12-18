# hix/captcha/vk

Redis / Valkey-ի վրա հիմնված անվիճակ սեղմումային հաստատման կոդերի սերմերի պահոց։

Իրականացնում է [captcha](https://github.com/anydb-run/api/tree/main/captcha)-ի `Store` հատկանիշը՝ թողարկված մարտահրավերների տասնվեցական սերմերը TTL-ով բանալիների տեսքով գրելով Valkey կամ Redis, իսկ ստուգման ժամանակ կատարում է ատոմային ջնջում՝ կրկնակի կիրառումը կանխելու համար․ հարմար է բազմաինստանսային ծառայությունների և Cloudflare Workers-ի անվիճակ տեղակայումների համար։

Հաստատման կոդի միջնորդ ծրագիրը և գծային արձանագրության փաթեթավորումը տե՛ս [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), իսկ Valkey հաճախորդը՝ [vk](https://github.com/anydb-run/api/tree/main/vk)։

## Օգտագործման օրինակ

`moon.pkg`-ում ներմուծեք՝

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Փոխանցեք `@vk_client.Executor`-ը իրականացնող ցանկացած հաճախորդի օրինակ՝ պահոց կառուցելու և հաստատման կոդի ծառայությանը միացնելու համար։

```moonbit
// Կառուցեք պահոցը՝ օգտագործելով Valkey հաճախորդը կամ Peer հաճախորդը (բանալիների լռելյայն նախածանցը՝ "cap:")։
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Միջերեսի նկարագրություն

- `VkCaptchaStore(exec, prefix?)`: կառուցում է `@vk_client.Executor`-ի վրա հիմնված հաստատման կոդի պահոց, բանալիների լռելյայն նախածանցը՝ `"cap:"`
- `Store::put(seed, ttl_s~)`: կատարում է `SET <prefix><hex_seed> 1 EX <ttl_s>`՝ ստուգման ենթակա սերմը գրելու համար
- `Store::del(seed)`: կատարում է `DEL <prefix><hex_seed>`՝ սպառելով սերմը և վերադարձնելով՝ արդյոք այն առկա է․ ստորին փոխանցման կամ արձանագրության բոլոր խափանումները միասնականորեն վերածվում են `StoreError`-ի
