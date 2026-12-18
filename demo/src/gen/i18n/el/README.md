# demo/app/gen

Αυτόματο πακέτο συγκολλητικής ύλης για διανομή διαδρομών RPC και κωδικοποίηση–αποκωδικοποίηση παραμέτρων, που δημιουργήθηκε από το [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) για την εφαρμογή παραδείγματος· μην το επεξεργάζεστε χειροκίνητα.

Συγκεντρώνει όλες τις δημόσιες ασύγχρονες συναρτήσεις από τα [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) και [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) και παρέχει σταθερές αριθμητικές σταθερές αναγνωριστικών συναρτήσεων, προσαρμογείς σημείων τελικού διακομιστή και συναρτήσεις ενοποίησης με ένα κλικ.

## Επαναδημιουργία

Μετά την τροποποίηση των ορισμών διεπαφής κάτω από τον `demo/app/api`, εκτελέστε τον γεννήτρια κώδικα για την ανανέωση του πακέτου και των δηλώσεων του εμπρόσθιου μέρους:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Εξερχόμενες διεπαφές

- `mount(router, cfg?)`: Ενοποιεί τις διαδρομές `PUT /todo` και `PUT /probe` στον `@srv.Router` και επιστρέφει τον δρομολογητή
- `todo_service(cfg?)` / `probe_service(cfg?)`: Δημιουργούν αντίστοιχα το περιβάλλον `@core.RpcService` για κάθε ομάδα
- `TodoHandler` / `ProbeHandler`: Στατικοί τύποι διανομής που υλοποιούν το `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: Σταθερές αναγνωριστικών συναρτήσεων τύπου `UInt32` που αντιστοιχούν σε κάθε απομακρυσμένη διαδικασία
