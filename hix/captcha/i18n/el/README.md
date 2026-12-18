# hix/captcha

Ενδιάμεσο λογισμικό captcha επιλογής σημείου και συσκευασία πρωτοκόλλου γραμμής για τον RPC διακομιστή `hix`.

Μετά την προσάρτηση του ενδιάμεσου λογισμικού διαδρομής HTTP, διαχειρίζεται αυτόματα την αποστολή ερωτημάτων στο `POST /captcha` και, όταν η συνάρτηση επεξεργασίας RPC καλεί το `extract_captcha`, αποκωδικοποιεί τις συντεταγμένες κλικ του χρήστη από το επιπλέον φορτίο των μαζικών αιτημάτων, καλεί την υποκείμενη επαλήθευση και, σε περίπτωση αποτυχίας ή απουσίας, αποστέλλει αυτόματα νέο ερώτημα και πλαίσιο κατάστασης `Captcha`.

Για την υποκείμενη μηχανή captcha σωματιδίων, δείτε το [captcha](https://github.com/anydb-run/api/tree/main/captcha)· για την αποθήκευση σπόρων χωρίς κατάσταση με βάση το Valkey/Redis, δείτε το [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Παράδειγμα χρήσης

Εισαγάγετε στο `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Προσαρτήστε το ενδιάμεσο λογισμικό captcha και εξαγάγετε την επαλήθευση στα προστατευμένα σημεία RPC:

```moonbit
// Αρχικοποιήστε την υποκείμενη παρουσία captcha και προσαρτήστε το ενδιάμεσο λογισμικό (προεπιλεγμένη ακρόαση POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Καλέστε τον εξαγωγέα μέσα στις διεπαφές RPC που απαιτούν επαλήθευση ανθρώπου-μηχανής
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Περιγραφή διεπαφών

### Ενδιάμεσο λογισμικό και εξαγωγέας

- `DEFAULT_CAPTCHA_PATH`: η προεπιλεγμένη διαδρομή δημιουργίας πρόκλησης `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: το μέγιστο επιτρεπόμενο μέγεθος σε bytes του επιπλέον φορτίου της απάντησης κλικ
- `CaptchaLayer(cap, path?)`: υλοποιεί το `@srv.Layer`, παρεμβάλλεται στο `POST <path>`, επιστρέφει πρόκληση κωδικοποιημένη σε `icode` και ορίζει `Cache-Control: no-store`, ενώ παράλληλα εισάγει το υποκείμενο σύστημα επαλήθευσης στα κατώτερα RPC
- `Captcha()`: τύπος σήμανσης επιτυχούς επαλήθευσης captcha
- `extract_captcha(ctx)`: αποκωδικοποιεί την απάντηση κλικ από το `ctx.captcha_answer()` και την επαληθεύει (μόνο μία φορά ανά παρτίδα)· όταν απουσιάζει ή η επαλήθευση αποτυγχάνει, δημιουργεί νέα πρόκληση και εκτοξεύει `Status(Captcha, ...)` με κωδικοποιημένο φορτίο

### Πρωτόκολλο γραμμής και βοηθητικά κωδικοποίησης

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: τύπος συσκευασίας σπόρου captcha σταθερού μήκους 16 bytes
- `WireKind` / `WireRound` / `WireChallenge`: δομές πρωτοκόλλου γραμμής πρόκλησης ευθυγραμμισμένες με το `Captcha.hix` του εμπρόσθιου μέρους, με υποστήριξη `icode_encode()` και `icode_decode(bytes, limit?)`
- `ClickAnswer`: δομή απάντησης που υποβάλλει το εμπρόσθιο μέρος, περιλαμβάνει `seed` και πίνακα συντεταγμένων `clicks`
- `encode_challenge(ch)`: μετατρέπει το `@captcha.Challenge` σε `WireChallenge` και το κωδικοποιεί σε bytes
- `decode_click_answer(bytes)`: αποκωδικοποιεί την απάντηση του πελάτη και επιστρέφει `(seed, Array[@captcha.Click])`
