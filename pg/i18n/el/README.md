# pg

Ασύγχρονος πελάτης PostgreSQL υλοποιημένος πλήρως σε MoonBit, που υποστηρίζει στόχους Native και Cloudflare Workers `cloudflare:sockets` Wasm-GC μέσω κοινού pipeline και επιπέδου μεταφοράς.

Υποστηρίζει έλεγχο ταυτότητας SCRAM-SHA-256 / MD5 / απλού κειμένου, Direct TLS και αναβάθμιση StartTLS, ταυτόχρονα αιτήματα pipeline, αποκλειστική συναλλαγή `with_tx` με αυτόματη επαναφορά, cache προετοιμασμένων δηλώσεων σταθερού μεγέθους βασισμένη σε `@lru.Lru`, συγχώνευση προετοιμασίας σε cache miss με ένα γύρο δικτύου, ασύγχρονα κανάλια ειδοποιήσεων `LISTEN` / `NOTIFY`, οριοθετημένη δεξαμενή συνδέσεων (`Pool`), καθώς και failover μεταξύ πολλών ομοτίμων κόμβων και hedged δημιουργία συνδέσεων (`PeerClient` και `ReadOnly`).

## Παράδειγμα χρήσης

Εισαγωγή στο `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Σύνδεση σε μεμονωμένο PostgreSQL μέσω συμβολοσειράς σύνδεσης και εκτέλεση ταυτόχρονων ερωτημάτων και συναλλαγών:

```moonbit
// Δημιουργία διαμόρφωσης μέσω URI και αυτόματη διαχείριση κλεισίματος με with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Επαναχρησιμοποίηση ταυτόχρονου pipeline και επιτυχία cache προετοιμασμένων δηλώσεων εντός της ίδιας σύνδεσης
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Αποκλειστική συναλλαγή: αποστολή ROLLBACK μέσω protect_from_cancel όταν η συνάρτηση πετά σφάλμα ή υφίσταται ασύγχρονη ακύρωση
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Ενεργοποίηση δρομολόγησης υψηλής διαθεσιμότητας και επαναλήψεων μόνο ανάγνωσης για πολλούς ομότιμους κόμβους PostgreSQL:

```moonbit
// Υποστήριξη ανάλυσης συμβολοσειράς σύνδεσης πολλών κόμβων διαχωρισμένων με κόμμα και hedged δημιουργίας συνδέσεων
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // Το read_only() ενθυλακώνει τη διεπαφή Executor, με failover και ασφαλή επανάληψη όταν διακόπτεται η μεταφορά
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Τα ερωτήματα εγγραφής δεν επαναλαμβάνονται σιωπηλά μετά από αποσύνδεση
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Σχεδιασμός βελτιστοποίησης επιδόσεων

- Κοινή χρήση του [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` για συγχώνευση μικροπαρτίδων πλήρους διπλής κατεύθυνσης (η `auto_pipeline` είναι ενεργοποιημένη από προεπιλογή, με δυνατότητα ρύθμισης ή απενεργοποίησης μέσω των `auto_pipeline` και `auto_pipeline_limit`): οι ταυτόχρονες αιτήσεις στην ίδια σύνδεση συγχωνεύονται σε μικροπαρτίδες εγγραφής μέσω τεμαχίων χρονοπρογραμματισμού και αποστέλλονται, ενώ οι απαντήσεις τοποθετούνται κατά σειρά καλωδίου στους συναρματισμούς ανάγνωσης Leader-Follower
- Ακύρωση ερωτημάτων εκτός ζεύγους και παρατηρησιμότητα: ο `Client` καταγράφει το `BackendKeyData` κατά το στάδιο χειραψίας, με δυνατότητα αποστολής `CancelRequest` μέσω του `cancel_query()` για διακοπή επιβραδυμένων ερωτημάτων στον διακομιστή, υποστηρίζοντας περιοδική ακύρωση μέσω `cancel_on_timeout` και καταγραφή χρόνου εκτέλεσης SQL μέσω του εγχειριστηρίου `on_query`
- `COPY` ροή εισαγωγής/εξαγωγής: μέσω αποκλειστικών διαύλων υποστηρίζεται συγχρονισμένα η μαζική εγγραφή `copy_in` και η ανάδοση καρέ προς καρέ `copy_out`, σε συνδυασμό με το περιορισμένο pool συνδέσεων `Pool` για απομόνωση ταυτόχρονων συναλλαγών
- `@lru.Lru` προσωρινή μνήμη προ-μεταγλωττισμένων εντολών, αποκωδικοποίηση στηλών δυαδικών αποτελεσμάτων και απομάκρυνση διπλοτύπων σε μία διέλευση: τα SQL ίδιας μορφής αποθηκεύονται προσωρινά ανά φέσι OID παραμέτρων ως προ-μεταγλωττισμένες χειρολαβές· κατά την πρώτη εισαγωγή πίνακα στην προσωρινή μνήμη, το `result_formats` υπολογίζεται εκ των προτέρων βάσει του `@pg_proto.supports_binary_result`. Κατά εκτέλεση με έγκριση προσωρινής μνήμης, για στήλες με ικανότητα άμεσης δυαδικής αποκωδικοποίησης ζητείται δυαδική μορφή αποτελέσματος, ενώ για προσαρμοσμένους `type_map` ή στήλες ημερομηνίας/ώρας διατηρείται η κειμενική μορφή· κατά ταυτόχρονη εκκίνηση από κρύο ίδιου SQL, οι αιτήσεις προ-μεταγλωττισμού συγχωνεύονται μέσω του `@rt.Waiter`· κατά την αποβολή από την προσωρινή μνήμη, τα μηνύματα `Close(S)` συγχωνεύονται σε μία μόνο διέλευση για τη νέα εντολή
- Προστασία κατάστασης συναλλαγής: απαγόρευση αποστολής ανεξάρτητων `BEGIN`, `COMMIT`, `ROLLBACK` εκτός `with_tx`. Σε περίπτωση εξαίρεσης εντός `with_tx` ή ακύρωσης από εξωτερικό `@rt.race`, αποστέλλεται `ROLLBACK` στην μη ακυρώσιμη περιοχή

## Περιγραφή διεπαφών

### Ρυθμίσεις και αυτοτελής πελάτης

- `Config::from_url(url)`: ανάλυση συμβολαίων σύνδεσης `postgres://` / `postgresql://`, υποστηρίζονται τα `sslmode` (τα `prefer` / `allow` ορίζουν `tls_optional`, με επιστροφή σε μη κρυπτογραφημένη σύνδεση όταν ο διακομιστής απορρίπτει TLS· τα `require` / `verify-*` απαιτούν TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` και `auto_pipeline`. Ο `Config` υποστηρίζει επίσης τις ρυθμίσεις `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` και `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: δομή ασύγχρονων ειδοποιήσεων, περιλαμβάνει τα `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: περιορισμένο ασύγχρονο pool συνδέσεων βασισμένο σε σηματοδότες, υποστηρίζει τα `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` και υλοποιεί το `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Η υλοποίηση του `Executor` χρειάζεται μόνο να παρέχει τα `query` και `simple_query`· τα `query_one` και `exec` προσφέρουν προεπιλεγμένες υλοποιήσεις βάσει του `query`

### Ετερότροποι πελάτες υψηλής διαθεσιμότητας και τύποι σφαλμάτων

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Μέσω του `node : Config` επαναχρησιμοποιείται το πρότυπο διαμόρφωσης ενός μόνο κόμβου και, σε συνδυασμό με τη συλλογή ετερότροπων κόμβων και τις παραμέτρους εκπομπής και αντιστάθμισης, η διαδρομολόγηση γίνεται από το [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Υλοποιεί το `Executor` για διαδρομές μόνο ανάγνωσης και παρέχει το `query_scalar`, ώστε η λογική του αποθετηρίου να μπορεί να εναλλάσσει μεταξύ ετερότροπων δευτερεύοντων κόμβων ή του ίδιου κύριου παραδείγματος
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`· παρέχει τις μεθόδους `is_transport()` και `message()`

Η κωδικοποίηση και αποκωδικοποίηση του πρωτοκόλλου χαμηλού επιπέδου περιγράφεται στο [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Τοπική δοκιμή με δοχεία

Ο κατάλογος περιλαμβάνει ένα περιβάλλον δοκιμών PostgreSQL SCRAM-SHA-256 με δύο κόμβους· δείτε το [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Ορίστε το `ANYDB_LIVE_DOCKER=1` και εκτελέστε το `moon test --target native pg` για να εκτελέσετε ολοκληρωμένες δοκιμές από άκρο σε άκρο με πραγματική βάση δεδομένων.
