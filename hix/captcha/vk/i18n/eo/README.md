# hix/captcha/vk

Senstata semena-stoka backend por klak-kontrolkodoj bazita sur Redis / Valkey.

Realigas la trajton `Store` de [captcha](https://github.com/anydb-run/api/tree/main/captcha), skribante la dekkiesiman semenon de jam eldonitaj defioj en Valkey aŭ Redis kiel ŝlosilon kun TTL, kaj dum kontrolado efektivigas atoman forigon por malhelpi ripetan sendadon; ĝi taŭgas por servoj kun pluraj ekzempleroj kaj senstataj deplojoj per Cloudflare Workers.

La kontrolkodan mezan programon kaj la liniprotokolan enkapsigon vidu en [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), kaj la Valkey-klienton vidu en [vk](https://github.com/anydb-run/api/tree/main/vk).

## Ekzemplo de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Transdonu ajnan klientan ekzempleron realigantan `@vk_client.Executor` por konstrui la stokadon kaj konekti ĝin al la kontrolkoda servo:

```moonbit
// Konstruu stokadon per Valkey-kliento aŭ Peer-kliento (la defaŭlta ŝlosila prefikso estas "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Interfaca priskribo

- `VkCaptchaStore(exec, prefix?)`: konstruas kontrolkodan stokadon bazitan sur `@vk_client.Executor`, kun la defaŭlta ŝlosila prefikso `"cap:"`
- `Store::put(seed, ttl_s~)`: plenumas `SET <prefix><hex_seed> 1 EX <ttl_s>` por skribi semenon atendantan kontrolon
- `Store::del(seed)`: plenumas `DEL <prefix><hex_seed>` por konsumi la semenon kaj returni ĉu ĝi ekzistis; ĉiuj subaj transsendaj aŭ protokolaj eraroj estas unuecigitaj al `StoreError`
