# hix/captcha/vk

Redis / Valkey-n oinarritutako estaturik gabeko klik-egiaztapenaren hazbehe-biltegiratze-bueltakoa.

[captcha](https://github.com/anydb-run/api/tree/main/captcha)ren `Store` ezaugarria gauzatzen du; jaulkitako erronken hazbehe hexadecimalak TTL duen giltza gisa idazten ditu Valkey-n edo Redis-en, eta egiaztapenean ezabatze atomikoa egiten du berrabiarazpenak saihesteko. Hainbat instantziako zerbitzuetarako eta Cloudflare Workers-en estaturik gabeko hedapenetarako egokia da.

Egiaztapenaren bitartekariaren eta lineako protokoloaren enkapsulazioa [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) atalean ikus daiteke; Valkey bezeroa, berriz, [vk](https://github.com/anydb-run/api/tree/main/vk) atalean.

## Erabilera-adibidea

Sartu `moon.pkg` fitxategian:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Pasatu `@vk_client.Executor` inplementatzen duen edozein bezero-instantzia biltegia sortzeko eta egiaztapen-zerbitzura konektatzeko:

```moonbit
// Eraiki biltegia Valkey bezeroarekin edo Peer bezeroarekin (giltza-azaurrea, berez, "cap:" da)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Interfazearen deskribapena

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor`-n oinarritutako egiaztapen-biltegia sortzen du; giltza-azaurrea, berez, `"cap:"` da
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` egiten du egiaztatzeko zain dagoen hazbehea idazteko
- `Store::del(seed)`: `DEL <prefix><hex_seed>` egiten du hazbehea kontsumitzeko eta existitzen ote den itzultzeko; beheko geruzako transmisio- edo protokolo-akats guztiak `StoreError` bihurtzen dira
