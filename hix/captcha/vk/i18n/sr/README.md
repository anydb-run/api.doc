# hix/captcha/vk

Stateless backend za skladištenje seedova klik-CAPTCHA potvrda, zasnovan na Redisu / Valkeyju.

Implementira `Store` karakteristiku iz [captcha](https://github.com/anydb-run/api/tree/main/captcha); upisuje heksadecimalne seedove već izdatih izazova u Valkey ili Redis kao ključeve sa TTL, a prilikom verifikacije izvršava atomsko brisanje radi sprečavanja ponovnog igranja; pogodno za usluge sa više instanci i stateless raspodele na Cloudflare Workersu.

Za middleware za CAPTCHA i enkapsulaciju linijskog protokola pogledajte [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); za Valkey klijenta pogledajte [vk](https://github.com/anydb-run/api/tree/main/vk).

## Primer upotrebe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Proslediti bilo koju instancu klijenta koja implementira `@vk_client.Executor` radi konstrukcije skladišta i povezivanja sa uslugom CAPTCHA:

```moonbit
// Konstruisati skladište pomoću Valkey klijenta ili Peer klijenta (podrazumevani prefiks ključa je "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Opis interfejsa

- `VkCaptchaStore(exec, prefix?)`: Konstruiše CAPTCHA skladište zasnovano na `@vk_client.Executor`, podrazumevani prefiks ključa je `"cap:"`
- `Store::put(seed, ttl_s~)`: Izvršava `SET <prefix><hex_seed> 1 EX <ttl_s>` radi upisivanja seeda na verifikaciju
- `Store::del(seed)`: Izvršava `DEL <prefix><hex_seed>` radi potrošnje seeda i vraća da li je postojao; greške u prenosu ili protokolu na nižem nivou se uniformno konvertuju u `StoreError`
