# http/bench/tcp

HTTP/1.1 Σύγκριση βάσης αναφοράς απόδοσης διακομιστή TCP loopback, υπό ταυτόχρονη φόρτωση μέσω loopback στον ίδιο υπολογιστή, συγκρίνεται η απόδοση του εσωτερικού [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) με εκείνη του επίσημου `moonbitlang/core/async/http` διακομιστή.

Για το μικρο-τεστ βάσης αναφοράς επίπεδου μνήμης, δείτε το [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Τρόπος εκτέλεσης

Αυτή η βάση αναφοράς υποστηρίζει μόνο τον στόχο Native και μπορεί να εκτελεστεί απευθείας ή μέσω συνολικού σεναρίου για παραγωγή σύγκρισης απόδοσης:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Στοιχεία αξιολόγησης

- `tcp_get_c1_300`: συνεχόμενα αιτήματα `GET /health` μέσω μίας μόνιμης σύνδεσης
- `tcp_get_c16_1600`: ταυτόχρονα αιτήματα `GET /health` μέσω πολλαπλών μόνιμων συνδέσεων
- `tcp_put128_c16_1600`: ταυτόχρονα αιτήματα αντανακλάσεως `PUT /echo` μέσω πολλαπλών μόνιμων συνδέσεων με φορτίο 128 byte
