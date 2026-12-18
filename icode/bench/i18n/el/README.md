# icode/bench

Suite δοκιμών βάσης για τη σειριοποίηση του MoonBit, που συγκρίνει τις επιδόσεις και το μέγεθος των `icode`, `moonbitlang/protobuf` και της βιβλιοθήκης προτύπου `@json` στο ίδιο σύνολο δεδομένων.

## Σύνολο δεδομένων δοκιμών

- `log`: 10.000 δομημένα αρχεία καταγραφής πρόσβασης
- `mesh`: πλέγμα 25.000 κορυφών τριγώνων 3D
- `minecraft_savedata`: 500 βαθιά εμπεδωμένα αρχεία αποθήκευσης παικτών
- `mk48`: 1.000 καρέ ενημερώσεων οντοτήτων και εδάφους σε πραγματικό χρόνο

## Εκτέλεση αξιολόγησης

Εκτελέστε τη δοκιμή βάσης σε λειτουργία release τόσο σε Native όσο και σε Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Εκτελέστε όλους τους ελέγχους κύκλου αναπαραγωγής κωδικοποίησης-αποκωδικοποίησης και τις δοκιμές καπνού του `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Ανάλυση επιδόσεων και δημιουργία διαγραμμάτων

Συλλέξτε δείγματα κρίσιμων σημείων από το Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Εξαγάγετε το κειμενικό ενδιάμεσο κώδικα (WAT) του Wasm-GC για ανάλυση ενσωματώσεων και ελέγχων ορίων:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Προεπισκόπηση τοπικά ή μεταφόρτωση του διαγράμματος SVG σύγκρισης των τριών βιβλιοθηκών και ενημέρωση του εγγράφου αξιολόγησης:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
