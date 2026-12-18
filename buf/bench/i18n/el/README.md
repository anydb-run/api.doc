# buf/bench

Πλαίσιο δοκιμών επιδόσεων για υψηλής απόδοσης αποθηκευτικούς χώρους byte και σάρωση μηδενικής αντιγραφής, που συγκρίνει το [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` και `ReadBuf`) με το `@buffer.Buffer` και το `BytesView` της βασικής βιβλιοθήκης, καθώς και με υλοποιήσεις ανάλυσης τιμών.

## Τρόπος εκτέλεσης

Εκτελέστε τις δοκιμές επιδόσεων σε λειτουργία release σε περιβάλλον Native ή Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Εκτελέστε το σενάριο δοκιμών για την παραγωγή διαγραμμάτων σύγκρισης ή για τον εντοπισμό σημείων υψηλού κόστους:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Στοιχεία αξιολόγησης

- `push_u32_le_4k` / `push_u64_le_4k`: μαζική εγγραφή 32-bit και 64-bit μη προσημασμένων ακεραίων σε little-endian διάταξη
- `push_bytes_64k` / `push_utf8_4k`: προσθήκη μεγάλων τεμαχίων byte και εγγραφή κωδικοποιημένων συμβολοσειρών ASCII/UTF-8
- `frame_mux_4k`: μαζική εγγραφή πολλαπλών δυαδικών πακέτων με επαναπλήρωση μήκους (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: γρήγορη σάρωση από το `ReadBuf` για ένα μόνο byte (`\n`) και για το ζεύγος αλλαγής γραμμής (`\r\n`)
- `parse_i64_64x18`: μαζική ανάλυση δεκαδικών ακεραίων ASCII μέσω του `ReadBuf::parse_ascii_int64`
