# hix/captcha/vk

Redis / Valkey -perustainen tilaton CAPTCHA-siementen tallennusbackendi.

Realisoi [captcha](https://github.com/anydb-run/api/tree/main/captcha) -projektin `Store`-traitin kirjoittamalla jo myönnettyjen haasteiden heksadesimaalisen siemen Valkeyyn tai Redis-tietokantaan TTL-avaimella sekä suorittamalla tarkistuksen yhteydessä atomisen poiston uusintatoimitusten estämiseksi. Soveltuu moniinstanssisiin palveluihin ja tilattomiin Cloudflare Workers -käyttöönottoihin.

CAPTCHA-välitysohjelmiston ja linjaprotokollan kapseloinnin löytyy osoitteesta [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), ja Valkey-asiakaspuolen osoitteesta [vk](https://github.com/anydb-run/api/tree/main/vk).

## Käyttöesimerkki

Otetaan käyttöön tiedostossa `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Siirrä mikä tahansa `@vk_client.Executor`-rajapinnan toteuttava asiakasinstanssi, jotta tallennus voidaan luoda ja liittää CAPTCHA-palveluun:

```moonbit
// Luo tallennus Valkey-asiakkaalla tai Peer-asiakkaalla (oletusavainprefiksi on "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Rajapinnan kuvaus

- `VkCaptchaStore(exec, prefix?)`: Luo `@vk_client.Executor`-pohjainen CAPTCHA-tallennus; oletusavainprefiksi on `"cap:"`
- `Store::put(seed, ttl_s~)`: Suorittaa komennon `SET <prefix><hex_seed> 1 EX <ttl_s>` kirjoittaakseen tarkistettavan siemenen
- `Store::del(seed)`: Suorittaa komennon `DEL <prefix><hex_seed>`, kuluttaa siemenen ja palauttaa, onko se olemassa. Alustason siirto- tai protokollavirheet muunnetaan aina `StoreError`-virheiksi
