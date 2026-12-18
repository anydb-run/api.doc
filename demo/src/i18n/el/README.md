# demo/app

Το βασικό πακέτο συναρμολόγησης δρομολογίων για μια διαλειτουργική εφαρμογή-παράδειγμα πλήρους στοίβας, με υποστήριξη εκτέλεσης σε Native και Cloudflare Workers.

Ενσωματώνει τις υπηρεσίες RPC `/todo` και `/probe` που παράγονται από τον γεννήτρια κώδικα, το endpoint ελέγχου υγείας `/health`, το CAPTCHA κλικ, τα cookie συσκευής, τον περιορισμό ρυθμού σώματος αιτήματος, το CORS, την ανάλυση πραγματικής IP και τα middleware καταγραφής αλυσίδας.

Οι ορισμοί των ενδεικτικών διεπαφών βρίσκονται στα [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) και [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), ενώ ο παραγόμενος κώδικας στο [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Παράδειγμα χρήσης

Εισαγάγετε στο `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Δημιουργήστε την υπηρεσία δρομολογίων και προσαρτήστε την στον κεντρικό διακομιστή HTTP:

```moonbit
// Δημιουργία στιγμιότυπου υπηρεσίας με την προεπιλεγμένη αποθήκευση CAPTCHA στη μνήμη
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ή ρητή παροχή προσαρμοσμένης αποθήκευσης CAPTCHA (π.χ. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Εκτελέστε ολοκληρωμένες δοκιμές όλων των μερών για να επαληθεύσετε τον έλεγχο υγείας, το CAPTCHA, τα μαζικά RPC, τη ροή ώθησης και τη διεπαφή ανίχνευσης:

```bash
moon test demo/app
```

## Περιγραφή διεπαφών

- `DEFAULT_BODY_LIMIT`: το προεπιλεγμένο ανώτατο όριο byte του σώματος αιτήματος, σταθερά ορισμένο σε 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: δημιουργεί ένα πλήρες `@srv.Service` χρησιμοποιώντας αποθήκευση CAPTCHA στη μνήμη· εάν δεν παρέχεται άλας σωστού μήκους, δημιουργείται αυτόματα τυχαίο
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: δημιουργεί υπηρεσία δρομολογίων χρησιμοποιώντας οποιοδήποτε backend αποθήκευσης που υλοποιεί το `@captcha.Store`, προσαρτώντας διαδοχικά τον έλεγχο υγείας, τα παραγόμενα δρομολόγια RPC καθώς και τα `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: επαναφέρει την κατάσταση αποθήκευσης των υποχρεώσεων του παραδείγματος στη μνήμη (για απομόνωση κατά τις δοκιμές)
