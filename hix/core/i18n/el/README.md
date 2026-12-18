# hix/core

Ο πυρήνας λειτουργίας RPC του διακομιστή `hix`, υπεύθυνος για την αποκωδικοποίηση μαζικών αιτημάτων, τον ταυτόχρονο προγραμματισμό υποκλήσεων και τη γραμμική επιστροφή πλαισίων απόκρισης με τη σειρά ολοκλήρωσης.

Συντονίζει τη συγγραφή των `Set-Cookie` και των κεφαλίδων απόκρισης μέσω του φραγμού συγγραφής κεφαλίδων, επαναχρησιμοποιεί μέσω της προσωρινής μνήμης μαζικού πλαισίου τα αποτελέσματα ασύγχρονης εξαγωγής (στοιχεία ταυτοποίησης, κωδικοί επαλήθευσης κ.λπ.) εντός της ίδιας παρτίδας και ακυρώνει αυτόματα τις εκκρεμείς εργασίες όταν ο πελάτης αποσυνδεθεί ή λήξει η προθεσμία.

Οι λεπτομέρειες του πρωτοκόλλου επικοινωνίας σε παραγωγή περιγράφονται στο [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), ενώ η βάση της υπηρεσίας HTTP βρίσκεται στο [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Παράδειγμα χρήσης

Εισαγάγετε στο `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Υλοποιήστε το `RpcHandler` και συνδέστε το ως υπηρεσία HTTP:

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // Πολλαπλές κλήσεις εντός της ίδιας παρτίδας μοιράζονται τα ίδια αποτελέσματα εξαγωγής
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Μετά την ανακήρυξη του writes_head, μπορούν να γραφούν με ασφάλεια κεφαλίδες απόκρισης και Cookie
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// Σύνδεση στο δρομολογητή και διαμόρφωση παραμέτρων μαζικής επεξεργασίας
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Περιγραφή διεπαφών

### Προγραμματισμός και διαμόρφωση υπηρεσίας

- `RpcHandler`: Χαρακτηριστικά διανομής σημείων τελικού διακομιστή, που περιλαμβάνουν το `func_meta(func_id)` και την ασύγχρονη `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: Στατικά μεταδεδομένα προγραμματισμού λειτουργίας, με πεδία `is_stream`, `writes_head` και `name`· οι προεπιλεγμένες τιμές μπορούν να δημιουργηθούν με το `FuncMeta::default()`
- `RpcConfig`: Ρυθμίσεις για το όριο μαζικής επεξεργασίας και τη λήξη προθεσμίας, που περιλαμβάνουν τα `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` και `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: Υπολογίζει το μέγιστο όριο byte του σώματος αιτήματος, συμπεριλαμβανομένης της επιβάρυνσης των μεταδεδομένων
- `RpcService(handler, cfg?)`: Συσκευάζει το `RpcHandler` σε `@srv.Service`, δέχεται μαζικά αιτήματα `PUT` και επιστρέφει πλαίσια γραμμικά
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: Η προεπιλεγμένη προθεσμία αναμονής σε χιλιοστά του δευτερολέπτου για τον φραγμό συγγραφής κεφαλίδων απόκρισης

### Πλαίσιο μαζικής επεξεργασίας και εξαγωγέας

- `Ctx(req, extra_li?, resp_headers?)`: Το κοινό πλαίσιο εκτέλεσης για ένα HTTP μαζικό αίτημα
- Εκτέλεση του `loader` μία φορά μόνο στην ίδια παρτίδα σύμφωνα με το τυποποιημένο κλειδί `ExtKey[T]`, με προσωρινή αποθήκευση αποτελέσματος ή σφάλματος
- `ExtKey()`：Διανομή καθολικά μοναδικού κλειδιού τύπου μαζικού εξαγωγέα
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`：Ανάγνωση των υποκείμενων κεφαλαίων αιτήματος, του τομέα, της αναλυθείσας διεύθυνσης IP του πελάτη, των χαρακτηριστικών αιτήματος και των μεταβλητών περιβάλλοντος
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`：Ανάγνωση φορτίου επέκτασης παρτίδας ή απάντησης επαλήθευσης σύμφωνα με το byte τύπου
- `Ctx::resp_headers()`：Λήψη του συνόλου κεφαλαίων απόκρισης που θα σταλούν μετά την απελευθέρωση του φραγμού εγγραφής
- `ClientIp` / `extract_client_ip(ctx)`：Εξαγωγή της διεύθυνσης IP του πελάτη αναλυθείσας μέσω `@mw.RealIp` ή διεύθυνσης συνομιλίας· η `to_string()` τη μετατρέπει σε συμβολοσειρά
- `SetHeader(ctx)`：Παρέχει `set(name, value)` και `append(name, value)` για εγγραφή κεφαλαίων απόκρισης
- `SetCookie(ctx)`：Παρέχει `set(attr)`, `set_max(name, value, domain?)` και `del(name, domain?)` για εγγραφή στο `Set-Cookie`

### Πλαίσια απόκρισης και ροϊκή αποστολή

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`：Αποστολή πλαισίου κατάστασης επιτυχίας και τιμής επιστροφής κωδικοποιημένης με `icode`
- `FrameTx::send_err(err)`：Αποστολή πλαισίου επιχειρησιακού σφάλματος και τιμής σφάλματος κωδικοποιημένης με `icode`
- Αποστολή πλαισίου κατάστασης συγκεκριμένου πρωτοκόλλου με αυτόματη απελευθέρωση του φραγμού εγγραφής
- `FrameTx::release_head()` / `FrameTx::is_closed()`：Χειροκίνητη απελευθέρωση του φραγμού εγγραφής ή ανίχνευση αν ο πελάτης έχει αποσυνδεθεί
- `StreamTx(tx)`：Ροϊκός αποστολέας διακομιστή που συσκευάζει το `FrameTx`, παρέχοντας `send(item)`, `send_raw(payload)` και `is_closed()`
- Εξαίρεση κατάστασης που εκτίθεται από τον εξαγωγέα ή τη βοηθητική λογική, περιλαμβάνει `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` και `message()`
