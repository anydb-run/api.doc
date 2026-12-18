# demo/cf

Παράδειγμα backend που εκτελεί δυαδικά RPC και διεπαφές κωδικών επαλήθευσης σε Cloudflare Workers Wasm-GC, βασισμένο στο [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), και ανιχνεύει κόμβους PostgreSQL και Valkey μέσω `cloudflare:sockets` (χωρίς φιλοξενία στατικών αρχείων).

Οι δυναμικές αιτήματα εισέρχονται σε κορουτίνες MoonBit μέσω γέφυρας callback μη-JSPI, υλοποιώντας δρομολόγηση επιχειρησιακών λειτουργιών και εναλλαγή αποτυχίας πολλαπλών κόμβων, ταυτοζόμενες με την εγγενή είσοδο.

Για συντονισμένη δοκιμή frontend (όπως το `Captcha.hix`), εκτελέστε `bun dev` στο `~/rs/any/webc` και χρησιμοποιήστε το `bun demo/cf/dev.js`, το οποίο παρακολουθεί προεπιλεγμένα την θύρα `18762`.

## Αρχιτεκτονική και επαναχρησιμοποίηση

- Βιβλιοθήκη προσαρμογής ανιχνευτή για πολλαπλούς στόχους [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): περιτυλίγει την ανάλυση των `PG_URL` και `VK_URL`, καθώς και τη λογική ανίχνευσης πολλαπλών κόμβων, για κοινή κλήση από αυτό το παράδειγμα και το [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Κόλλα είσοδου [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): κατά την αρχικοποίηση της μονάδας καταχωρεί τα `@cf_sock.init_cf_sockets()`, `@demo_db.register()` και την εργοστασία δρομολόγησης, ενώ εξάγει στον οικοδεσπότη τα `cf_on` και `http_start`
- Είσοδος γέφυρας socket [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): εγκαθιστά το `cloudflare:sockets` πάνω στην καθαρή γέφυρα HTTP, με το [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) να προωθεί απευθείας τα αιτήματα στο επίπεδο γέφυρας
- Κοινά σενάρια και βοηθητικά εργαλεία δοκιμών: το [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) είναι υπεύθυνο για την κωδικοποίηση/αποκωδικοποίηση δυαδικών πλαισίων και την ανάλυση αναγνωριστικών συναρτήσεων, το [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) συναρμολογεί τον κατάλογο εκτέλεσης του `workerd`, και το [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) παρέχει τοπικές υπηρεσίες προσομοίωσης

## Βελτιστοποίηση επιδόσεων και όγκου

- Ενσωματωμένες εντολές SIMD128: το [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) ενεργοποιεί το [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) για τους στόχους `wasm` και `wasm-gc`, επιταχύνοντας την ανάκτηση byte από αποθηκευτικούς χώρους με διανυσματικές εντολές `@simd`
- Ενιαίο προκαθορισμένο σύνολο βελτιστοποιήσεων: τα [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) και [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) διατηρούν το σύνολο δυνατοτήτων που υποστηρίζει το Cloudflare Workers, ενώ τα [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) και [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) τα έχουν ενεργοποιημένα από προεπιλογή
- Ισορροπία μεταξύ αποκοπής έκδοσης και αποσφαλμάτωσης: η κατασκευή Release ενεργοποιεί τα `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` και `--strip-*` για αφαίρεση τμημάτων αποσφαλμάτωσης· η κατασκευή Debug χρησιμοποιεί `-O1 -g` για διατήρηση συμβόλων αποσφαλμάτωσης, ενώ το σενάριο υποστηρίζει την υπεραναγραφή επιπέδου βελτιστοποίησης μέσω του `--opt`
- Βελτιστοποίηση συμβολοσειρών κατά τη σύνδεση: το [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) ενεργοποιεί τα `use-js-builtin-string` και `imported-string-constants` και, σε συνδυασμό με το `wasm_esm_integration_builtins`, μειώνει τον όγκο της γέφυρας συμβολοσειρών

## Οδηγίες διαμόρφωσης

- Όνομα στόχου Worker: εξάγετε το `CF_NAME` στο τοπικό `demo/cf/conf/cf/CF.js` ή αντικαταστήστε το μέσω της μεταβλητής περιβάλλοντος `CF_WORKER_NAME`· αν δεν διαμορφωθεί, γίνεται επαναφορά στο [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Διαπιστευτήρια διεπαφής: εξάγετε τα `CF_TOKEN` και `CF_ID` στο `~/.config/token/cf.js`
- Αναγνώριση βάσης δεδομένων και κρυφής μνήμης: Ορίστε τα `PG_URL`, `VK_URL` στο `demo/cf/conf/cf/env.js` ή μέσω μεταβλητών περιβάλλοντος. Πολλαπλοί ισοδύναμοι κόμβοι διαχωρίζονται με αγγλική κόμμα. Το [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) τα αναγνωρίζει ως `secret_text` για μεταφόρτωση και σύνδεση

```sh
# Παράδειγμα αλληλουχίας σύνδεσης πολλαπλών κόμβων
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Εκτέλεση και ανάπτυξη

```sh
# Εκτελέστε δοκιμές από άκρο σε άκρο που καλύπτουν τα demo/native και demo/cf (επαληθεύοντας SIMD128, RPC, κωδικούς επαλήθευσης και εναλλαγή αποτυχίας)
bun test ./demo/test.js

# Εκκινήστε την τοπική υπηρεσία ανάπτυξης workerd (παρακολουθεί προεπιλεγμένα το http://127.0.0.1:18762)
bun demo/cf/dev.js

# Μεταγλώττιση των παραγόμενων αρχείων με επίπεδα βελτιστοποίησης Debug και Release αντίστοιχα
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Συσκευασία, βελτιστοποίηση, μεταφόρτωση και ανάπτυξη στο Cloudflare Workers και εκτέλεση διαδικτυακού ελέγχου
bun demo/cf/dist.js
```
