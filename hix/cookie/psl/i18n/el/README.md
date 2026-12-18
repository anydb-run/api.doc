# hix/cookie/psl

Ανάλυση εγγραφίσιμων τομέων και επέκταση στρατηγικής τομέα Cookie με βάση τη λίστα κοινών καταλήξεων.

Με βάση την ενσωματωμένη βάση κανόνων, απομακρύνει κοινές καταλήξεις πολλαπλών επιπέδων και επαληθεύει την πόρτα και τους μη επιτρεπόμενους χαρακτήρες, παρέχοντας για το [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) τη στρατηγική `CookieDomain` για αυτόματη κοινή χρήση Cookie μεταξύ υποτομέων.

## Παράδειγμα χρήσης

Εισαγωγή στο `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Αυτόματη εξαγωγή του εγγραφίσιμου τομέα του αιτήματος και κοινή χρήση του Cookie της συσκευής:

```moonbit
// Ορίζει αυτόματα το Cookie Domain του api.example.com.cn σε example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Αναλύει και επαληθεύει ξεχωριστά τον εγγραφίσιμο τομέα
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Περιγραφή διεπαφής

- `auto_tld()`: Επιστρέφει τη στρατηγική `@cookie.CookieDomain` που υπολογίζει δυναμικά το eTLD+1 του εγγραφίσιμου τομέα βάσει του τομέα του αιτήματος· σε περίπτωση τομέα με μία μόνο ετικέτα, IP ή αμιγούς κοινής κατάληξης, υποχωρεί σε Host-Only
- `fixed(domain)`: Επαληθεύει αν η εισαγόμενη τιμή είναι νόμιμος εγγραφίσιμος τομέας που δεν αποτελεί κοινή κατάληξη· αν περάσει την επαλήθευση, δημιουργεί σταθερό `@cookie.CookieDomain`, διαφορετικά ρίπτει το `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Αναλύει το eTLD+1 που αντιστοιχεί στο κανονικοποιημένο όνομα κεντρικού υπολογιστή (αφαιρώντας την πόρτα, την τελική τελεία και μετατρέποντας σε πεζά)· αν η εισαγόμενη τιμή είναι IP, localhost, αμιγής κοινή κατάληξη ή έχει μη έγκυρη σύνταξη, επιστρέφει `None`
