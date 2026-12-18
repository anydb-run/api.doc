# hix/captcha/vk

Bezstanowe backendowe przechowywanie nasion captcha kliknięć oparte na Redis / Valkey.

Implementuje cechę `Store` z [captcha](https://github.com/anydb-run/api/tree/main/captcha), zapisując szesnastkowe nasiona wydanych wyzwań jako klucze z TTL w Valkey lub Redis, a podczas weryfikacji wykonuje atomowe usuwanie w celu zapobiegania odtwarzaniu; nadaje się do usług wieloinstancyjnych oraz bezstanowych wdrożeń w Cloudflare Workers.

Middleware captcha oraz opakowanie protokołu liniowego znajdują się w [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), a klient Valkey w [vk](https://github.com/anydb-run/api/tree/main/vk).

## Przykład użycia

Importuj w `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Przekaż dowolną instancję klienta implementującą `@vk_client.Executor`, aby utworzyć magazyn i podłączyć go do usługi captcha:

```moonbit
// Utwórz magazyn przy użyciu klienta Valkey lub klienta Peer (domyślny prefiks klucza to "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Opis interfejsu

- `VkCaptchaStore(exec, prefix?)`: Tworzy magazyn captcha oparty na `@vk_client.Executor`, z domyślnym prefiksem klucza `"cap:"`
- `Store::put(seed, ttl_s~)`: Wykonuje `SET <prefix><hex_seed> 1 EX <ttl_s>`, aby zapisać nasiono do weryfikacji
- `Store::del(seed)`: Wykonuje `DEL <prefix><hex_seed>`, aby zużyć nasiono i zwrócić informację o jego istnieniu; wszelkie błędy transmisji lub protokołu na niższym poziomie są konwertowane na `StoreError`
