# http/bench

Βασικά συστατικά του πρωτοκόλλου HTTP, αγωγός ενδιάμεσου λογισμικού και μικροβεντσάματα για αγωγική εξυπηρέτηση HTTP/1.1, που μετρούν τον χρόνο ανάλυσης κεφαλίδων αιτήματος, διανομής δρομολόγησης και επεξεργασίας συνδέσεων αγωγού μνήμης.

Καλύπτει τα [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) και [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)· για σύγκριση με πραγματικό TCP loopback, δείτε το [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Τρόπος εκτέλεσης

Εκτέλεση μικροβεντσαμάτων HTTP σε επίπεδο μνήμης σε περιβάλλον Native ή Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Εκτέλεση με ένα κλικ των μικροβεντσαμάτων Native και Wasm-GC, καθώς και της δοκιμής σύγκρισης με TCP loopback:

```bash
bun ./http/bench/script/run.js
```

## Στοιχεία αξιολόγησης

- `headers_get_set_64`: λειτουργίες αναζήτησης, ορισμού και διαγραφής ανεξάρτητες από πεζά-κεφαλαία γράμματα για τα `Headers`
- `cookie_get_multi_64`: εξαγωγή συγκεκριμένου πεδίου από κεφαλίδα αιτήματος `Cookie` με πολλαπλά ονόματα-αξίες μέσω του `@base.cookie_get`
- `router_mw_put_16`: διανομή δρομολόγησης αιτήματος `PUT` μέσω της στοίβας ενδιάμεσου λογισμικού `Cors`, `RealIp` και `TraceLog` στον `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: επεξεργασία αιτημάτων HTTP/1.1 αγωγού τύπου `GET` και `PUT` μέσω του `@h1.serve_conn` σε αγωγό μνήμης
