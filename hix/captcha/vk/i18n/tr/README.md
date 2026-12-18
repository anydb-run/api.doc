# hix/captcha/vk

Redis / Valkey tabanlı, durumdan bağımsız tıklama doğrulama kodu tohumu depolama arka ucu.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) projesinin `Store` trait'ini uygular; verilmiş challenge'ların onaltılık tohumlarını TTL'li anahtarlar olarak Valkey veya Redis'e yazar ve doğrulama sırasında tekrar oynatmayı önlemek için atomik silme gerçekleştirir. Çoklu örnekli hizmetler ve Cloudflare Workers durumdan bağımsız dağıtımları için uygundur.

Doğrulama kodu ara yazılımı ve hat protokolü sarmalayıcısı için [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) dizinine, Valkey istemcisi için [vk](https://github.com/anydb-run/api/tree/main/vk) dizinine bakın.

## Kullanım örneği

`moon.pkg` dosyasında dahil edin:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` arayüzünü uygulayan herhangi bir istemci örneğini aktararak depolama nesnesini oluşturun ve doğrulama kodu hizmetine bağlayın:

```moonbit
// Valkey istemcisi veya Peer istemcisi kullanarak depolama oluşturun (varsayılan anahtar öneki "cap:"'tir)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Arayüz açıklaması

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` tabanlı doğrulama kodu depolaması oluşturur, varsayılan anahtar öneki `"cap:"`'tır
- `Store::put(seed, ttl_s~)`: Doğrulanacak tohumu `SET <prefix><hex_seed> 1 EX <ttl_s>` ile yazar
- `Store::del(seed)`: `DEL <prefix><hex_seed>` ile tohumu tüketir ve mevcut olup olmadığını döndürür; alt katman iletim veya protokol hataları `StoreError`'a dönüştürülür
