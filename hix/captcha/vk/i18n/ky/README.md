# hix/captcha/vk

Redis / Valkey негизинде иштеген, абалсыз басуу аркылуу текшерүү (CAPTCHA) үлгүсүн сактоочу бэкенд.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) долбоорунун `Store` мүнөздөмөсүн ишке ашырып, берилген чакырыктын он алтын базалуу үлгүсүн TTL жөнгө алынган ачкыч менен Valkey же Redisке жазат; текшерүү учурунда кайталап колдонууну алдын алуу үчүн атомдук өчүрүүнү аткарат. Бир нече инстанстык кызматтарга жана Cloudflare Workers платформасындагы абалсыз жайгаштырууга ылайыктуу.

CAPTCHA ортоңку модулу жана сызыктуу протоколдун капсуляциясы үчүн [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) бөлүмүн, ал эми Valkey кардары үчүн [vk](https://github.com/anydb-run/api/tree/main/vk) бөлүмүн караңыз.

## Колдонуу мисалы

`moon.pkg` файлына киргизиңиз:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` мүнөздөмөсүн ишке ашырган каалаган кардар инстансын өткөрүп, сактагычты түзүп, CAPTCHA кызматына туташтырыңыз:

```moonbit
// Valkey кардарын же Peer кардарын колдонуп сактагычты түзүү (белгиленген ачкычтын префикси — "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Интерфейс түшүндүрмөсү

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` негизинде CAPTCHA сактагычын түзөт; белгиленген ачкычтын префикси — `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` буйругун аткарып, текшерилүүчү үлгүнү жазат
- `Store::del(seed)`: `DEL <prefix><hex_seed>` буйругун аткарып, үлгүнү колдонуудан чыгарат жана анын бар-жогун кайтарат; төмөнкү деңгээлдеги берүү же протокол каталары бирдей `StoreError` катасына айландырылат
