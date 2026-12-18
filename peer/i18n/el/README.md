# peer

Γενική βιβλιοθήκη διαχείρισης συνδέσεων υψηλής διαθεσιμότητας για πολλαπλούς ομότιμους κόμβους· παρέχει επιλογή στρατηγικών εξισορρόπησης φορτίου, εκθετική υποχώρηση με περίοδο ψύξης και διακοπή κυκλώματος, αποκλειστική συγχώνευση επανασύνδεσης, εναλλασσόμενη αντιστάθμιση δημιουργίας σύνδεσης και failover ασφαλές ως προς την ιδεμπότητα.

Κατάλληλο για περιβάλλοντα με πολλαπλούς ομότιμους κόμβους PostgreSQL, Valkey ή οποιουδήποτε stateless διακομιστή, αποσυνδέοντας τη διαχείριση συνδέσεων από τις στρατηγικές ασφάλειας ανάγνωσης-εγγραφής: η επανασύνδεση και η επανάληψη εκτελούνται μόνο όταν ο καλών δηλώνει ρητά ότι η λειτουργία είναι ιδεμποτική (`retry=true`) και η αποτυχία οφείλεται σε διακοπή στο επίπεδο μεταφοράς, αποτρέποντας τη σιωπηλή επαναποστολή εντολών εγγραφής.

## Παράδειγμα χρήσης

Εισαγωγή στο `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Ρύθμιση της λίστας ομότιμων κόμβων, της στρατηγικής ομαλής σταθμισμένης περιστροφής και της καθυστέρησης εναλλασσόμενης αντιστάθμισης:

```moonbit
// Ανάλυση συμβολοσειρών ομότιμων κόμβων (χρήση του default_port όταν δεν ορίζεται ρητά θύρα)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// Ενεργοποίηση του retry=true μόνο για λειτουργίες αποκλειστικά ανάγνωσης ή ιδεμποτικές, επιτρέποντας τη μετάβαση στον επόμενο ομότιμο κόμβο και επανάληψη μετά από διακοπή
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Αλγόριθμοι και απόδοση

- Εξισορρόπηση φορτίου: το `Order` υποστηρίζει γρήγορη διαδρομή που παρακάμπτει την ταξινόμηση όταν
- Εκθετική ψύξη αποφυγής: Αποφυγή για peer με συνεχόμενες αποτυχίες με διπλασιαζόμενο χρόνο ψύξης, ανώτατο όριο `max_cooldown_ms`, και μηδενισμός του μετρητή ψύξης μετά από επιτυχή επανασύνδεση
- Διασταυρούμενη αντιστάθμιση σύνδεσης: Όταν το `hedge_ms` είναι θετικό, αν η κύρια κλήση dial ξεπεράσει το όριο αντιστάθμισης χωρίς να έχει συνδεθεί, ξεκινά πρόωρα εφεδρικός κόμβος για ανταγωνιστική σύνδεση· όποιος πετύχει πρώτος αναλαμβάνει τη σύνδεση και ακυρώνει τον πιο αργό κλάδο
- Ταυτόχρονη επανασύνδεση singleflight: Επαναχρησιμοποιεί το [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), ώστε όταν πολλαπλές coroutines ενεργοποιούν ταυτόχρονα επανασύνδεση μετά από αποσύνδεση, να συγχωνεύονται αυτόματα σε μία μόνο προσπάθεια σύνδεσης

## Περιγραφή διεπαφής

### Ανάλυση κόμβων και στρατηγική επιλογής

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Ορισμός και μαζική ανάλυση peer κόμβων, με υποστήριξη IPv4, ονομάτων τομέα και μορφής `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Αντιστάθμιση σύνδεσης και διαχειριστής συνδέσεων

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: Σύνολο peer κόμβων και ρυθμίσεις backoff και αντιστάθμισης
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: Εκκίνηση διαδοχικής ή ταυτόχρονης αντισταθμισμένης κλήσης dial σύμφωνα με την ακολουθία επιλογής του `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, παρέχει τη μέθοδο `message()`

## Τοπική δοκιμή με containers

Μπορείτε να χρησιμοποιήσετε τη διαμόρφωση container στον κατάλογο για να προσομοιώσετε αστοχία κόμβου και εναλλαγή σε πραγματικό χρόνο, βλ. [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
