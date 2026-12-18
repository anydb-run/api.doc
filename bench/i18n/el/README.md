# bench

Βιβλιοθήκη υποστήριξης μικροδοκιμών επιδόσεων που μοιράζονται μεταξύ υποπακέτων, παρέχοντας προσαρμοστικό χρονομετρητή διαμέσου, κατασκευαστή ντετερμινιστικών δεδομένων δοκιμής και εργαλείο μορφοποίησης μετρικών JSON, με υποστήριξη για τους στόχους Native, Wasm, Wasm-GC και JS.

## Παράδειγμα χρήσης

Εισαγωγή στο `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Χρησιμοποιήστε τον προσαρμοστικό χρονομετρητή διαμέσου για να μετρήσετε τον χρόνο εκτέλεσης των συγχρονών και ασύγχρονων πυρήνων και να εξάγετε ενοποιημένες δομημένες μετρήσεις:

```moonbit
// Προετοιμάστε ντετερμινιστικές τομές εισόδου και εκτελέστε προσαρμοστική χρονομέτρηση μικροδοκιμών
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Εξάγετε μετρήσεις JSON σε μορφή ροής byte
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Περιγραφή διεπαφής

### Προσαρμοστική χρονομέτρηση διαμέσου

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: προσαρμόζει τον αριθμό επαναλήψεων μέσω ενός κύκλου προθέρμανσης ή χρονικού προϋπολογισμού και επιστρέφει `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: μετρά τη διάμεσο κατανάλωση μικροδευτερολέπτων ανά γύρο για ασύγχρονα φορτία εργασίας

### Ντετερμινιστικά δεδομένα και μετρήσεις JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: δημιουργεί αναπαραγώγιμες ψευδοτυχαίες ακολουθίες byte μεταξύ δοκιμών αναφοράς
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: κατασκευάζει αντικείμενα JSON τυπικών αποτελεσμάτων δοκιμών αναφοράς

Ο πηγαίος κώδικας και οι δοκιμές βρίσκονται στο [bench](https://atomgit.com/anydb/api/tree/main/bench).
