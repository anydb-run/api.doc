# hix/captcha/vk

Redis / Valkey əsaslı vəziyyətsiz klik CAPTCHA toxumu saxlama backendi.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) modulunun `Store` xüsusiyyətini həyata keçirir; artıq verilmiş çağırışların altılıq toxumlarını TTL-lü açar şəklində Valkey və ya Redis-ə yazır və yoxlama zamanı təkrar göndərmənin qarşısını almaq üçün atomik silmə əməliyyatı icra edir. Çox instanslı xidmətlər və Cloudflare Workers-da vəziyyətsiz yerləşdirmələr üçün uyğundur.

CAPTCHA middleware-i və xətt protokolu sarmalaması üçün [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), Valkey istemçisi üçün isə [vk](https://github.com/anydb-run/api/tree/main/vk) bölməsinə baxın.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` interfeysini həyata keçirən istənilən istemçi instansını ötürərək saxlama obyektini yaradın və CAPTCHA xidmətinə qoşun:

```moonbit
// Valkey istemçisi və ya Peer istemçisi vasitəsilə saxlama yaradın (varsayılan açar prefiksi "cap:"-dir)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Arayüz izahı

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` əsaslı CAPTCHA saxlama obyektini yaradır; varsayılan açar prefiksi `"cap:"`-dır.
- `Store::put(seed, ttl_s~)`: yoxlanacaq toxumu `SET <prefix><hex_seed> 1 EX <ttl_s>` əməliyyatı ilə yazır.
- `Store::del(seed)`: `DEL <prefix><hex_seed>` əməliyyatı ilə toxumu istehlak edir və onun mövcud olub-olmadığını qaytarır; alt qatdakı ötürmə və ya protokol xətaları birləşdirilərək `StoreError`-a çevrilir.
