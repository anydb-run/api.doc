# hix/captcha/vk

Redis / Valkey alapú, állapotmentes kattintásos CAPTCHA-magok tárolására szolgáló háttérrendszer.

Megvalósítja a [captcha](https://github.com/anydb-run/api/tree/main/captcha) `Store` jellemzőit: a már kiadott kihívások hexadecimális magjait TTL-vel ellátott kulcsként írja a Valkey-be vagy Redis-be, ellenőrzéskor pedig atomi törléssel megakadályozza az újrafeldolgozást. Többpéldányos szolgáltatásokhoz és Cloudflare Workers alapú állapotmentes üzembe helyezésekhez egyaránt alkalmas.

A CAPTCHA-közvetítőprogram és a vonalbeli protokoll csomagolását lásd: [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), a Valkey-kliensről lásd: [vk](https://github.com/anydb-run/api/tree/main/vk).

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Adjon át egy tetszőleges, `@vk_client.Executor` interfészt megvalósító klienspéldányt a tároló létrehozásához, majd kapcsolja be a CAPTCHA-szolgáltatásba:

```moonbit
// Tároló létrehozása Valkey-klienssel vagy Peer-klienssel (alapértelmezett kulcs-előtag: "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Interfészmeghatározás

- `VkCaptchaStore(exec, prefix?)`: CAPTCHA-tárolót hoz létre `@vk_client.Executor` alapján, alapértelmezett kulcs-előtag: `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` paranccsal elmenti az ellenőrzésre váró magot
- `Store::del(seed)`: `DEL <prefix><hex_seed>` paranccsal elfogyasztja a magot, és visszaadja, hogy létezett-e; az alrétegben fellépő hálózati vagy protokollhibákat egységesen `StoreError`-ra alakítja
