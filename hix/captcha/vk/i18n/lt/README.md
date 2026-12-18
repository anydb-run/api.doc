# hix/captcha/vk

Būsenos neturintis paspaudimų CAPTCHA sėklų saugojimo backendas, paremtas Redis / Valkey.

Įgyvendina [captcha](https://github.com/anydb-run/api/tree/main/captcha) `Store` savybę: išduotų iššūkių šešioliktaines sėklas su TTL raktais įrašo į Valkey arba Redis, o patikrinimo metu atominai jas ištrina, kad apsaugotų nuo pakartoto naudojimo. Tinka kelių instancijų paslaugoms ir būsenos neturinčiam diegimui su Cloudflare Workers.

CAPTCHA tarpinės programinės įrangos ir linijinio protokolo įpakavimą žr. [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), o Valkey klientą – [vk](https://github.com/anydb-run/api/tree/main/vk).

## Naudojimo pavyzdys

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Pateikite bet kurio `@vk_client.Executor` realizacijos kliento instanciją, kad sukurtumėte saugojimą ir prijungtumėte jį prie CAPTCHA paslaugos:

```moonbit
// Sukurkite saugojimą naudojant Valkey klientą arba Peer klientą (numatytasis raktų priešdėlis – "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Sąsajos aprašymas

- `VkCaptchaStore(exec, prefix?)`: sukuria CAPTCHA saugojimą, pagrįstą `@vk_client.Executor`, o numatytasis raktų priešdėlis yra `"cap:"`
- `Store::put(seed, ttl_s~)`: atlieka `SET <prefix><hex_seed> 1 EX <ttl_s>`, kad įrašytų tikrinimui skirtą sėklą
- `Store::del(seed)`: atlieka `DEL <prefix><hex_seed>`, sunaudodamas sėklą ir grąžindamas informaciją, ar ji egzistavo; visos žemesnio lygio perdavimo ar protokolo klaidos konvertuojamos į `StoreError`
