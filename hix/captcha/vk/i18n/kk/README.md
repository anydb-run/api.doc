# hix/captcha/vk

Redis / Valkey негізіндегі күйсіз басып-түртек анықтау белгісі тұқымын сақтау бэкэнді.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) жобасының `Store` сипаттамасын іске асырады: шығарылған сынақтардың он алтылық тұқымдарын TTL-і бар кілт ретінде Valkey немесе Redis-ке жазады, ал тексеру кезінде қайта пайдалануды болдырмау үшін атомарлы жою операциясын орындайды. Бірнеше инстансты қызметтер мен Cloudflare Workers-тағы күйсіз орналастыруларға жарамды.

Басып-түртек анықтау арасындағы бағдарламасы мен жолдық протокол қаптауы [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) жобасында, ал Valkey клиенті [vk](https://github.com/anydb-run/api/tree/main/vk) жобасында берілген.

## Қолдану мысалы

`moon.pkg` файлына енгізіңіз:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` интерфейсін іске асыратын кез келген клиент инстансын өткізіп, сақтау құрылымын жасап, оны басып-түртек анықтау қызметіне қосыңыз:

```moonbit
// Valkey клиенті немесе Peer клиенті арқылы сақтау құрылымын жасау (кілттердің алғықоспасы әдепкі бойынша "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Интерфейстер сипаттамасы

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` негізіндегі басып-түртек анықтау сақтау құрылымын жасайды; кілттердің алғықоспасы әдепкі бойынша `"cap:"`
- `Store::put(seed, ttl_s~)`: тексерілетін тұқымды `SET <prefix><hex_seed> 1 EX <ttl_s>` арқылы жазады
- `Store::del(seed)`: `DEL <prefix><hex_seed>` арқылы тұқымды тұтынып, оның бар-жоғын қайтарады; төменгі деңгейдегі деректер беру немесе протокол қателері бірыңғай түрде `StoreError`-ге айналады
