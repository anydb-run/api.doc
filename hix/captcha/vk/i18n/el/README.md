# hix/captcha/vk

Αποκεντρωμένο backend αποθήκευσης σπόρων για CAPTCHA κλικ που βασίζεται στα Redis / Valkey.

Υλοποιεί το χαρακτηριστικό `Store` του [captcha](https://github.com/anydb-run/api/tree/main/captcha), γράφοντας τον δεκαεξαδικό σπόρο μιας ήδη εκδοθείσας πρόκλησης σε Valkey ή Redis με TTL, και εκτελεί ατομική διαγραφή κατά την επαλήθευση για την αποτροπή επαναχρήσης· κατάλληλο για υπηρεσίες πολλαπλών στιγμιοτύπων και αποκεντρωμένες αναπτύξεις στο Cloudflare Workers.

Για το middleware CAPTCHA και τη συσκευασία πρωτοκόλλου γραμμής, ανατρέξτε στο [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)· για τον πελάτη Valkey, ανατρέξτε στο [vk](https://github.com/anydb-run/api/tree/main/vk).

## Παράδειγμα χρήσης

Εισαγάγετε στο `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Δημιουργήστε την αποθήκευση και συνδέστε τη με την υπηρεσία CAPTCHA, περνώντας οποιοδήποτε στιγμιοτύπο πελάτη που υλοποιεί το `@vk_client.Executor`:

```moonbit
// Δημιουργήστε την αποθήκευση με τον πελάτη Valkey ή τον πελάτη Peer (προεπιλεγμένο πρόθεμα κλειδιού: "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Περιγραφή διεπαφής

- `VkCaptchaStore(exec, prefix?)`: Δημιουργεί αποθήκευση CAPTCHA βασισμένη στο `@vk_client.Executor`, με προεπιλεγμένο πρόθεμα κλειδιού `"cap:"`
- `Store::put(seed, ttl_s~)`: Εκτελεί το `SET <prefix><hex_seed> 1 EX <ttl_s>` για να γράψει τον σπόρο που εκκρεμεί επαλήθευση
- `Store::del(seed)`: Εκτελεί το `DEL <prefix><hex_seed>` για να καταναλώσει τον σπόρο και επιστρέφει αν υπήρχε· σφάλματα υποκείμενης μεταφοράς ή πρωτοκόλλου μετατρέπονται ομοιόμορφα σε `StoreError`
