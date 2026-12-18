# buf

Βιβλιοθήκη μηδενικής αντιγραφής, επεκτάσιμων αποθηκών byte, ολισθαίνουσας ροής ανάγνωσης και ανάγνωσης/εγγραφής ακεραίων σε little-endian και big-endian, με ταυτόχρονη υποστήριξη των στόχων Native, Wasm-GC, Wasm και JS.

Χρησιμοποιεί το `FixedArray[Byte]` ως συνεχή αποθήκευση χαμηλού επιπέδου· η πλευρά εγγραφής `ByteBuf` παρέχει ενσωματωμένη εγγραφή ακεραίων και επιστροφή στο αρχικό σημείο, ενώ η πλευρά ανάγνωσης `ReadBuf` παρέχει ολισθαίνον παράθυρο με αθροιστικά γραμμικό χρόνο και αναζήτηση ακεραίων, ASCII, UTF-8 και οριοθετητών γραμμών χωρίς αντιγραφή, συρρικνώνοντας και επιστρέφοντας μνήμη κατά την ανενεργία.

## Παράδειγμα χρήσης

Εισαγωγή στο `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Χρησιμοποιήστε το `ByteBuf` για να συνθέσετε δυαδικά μηνύματα και να συμπληρώσετε το μήκος, και το `ReadBuf` για ροή ανάλυσης πακέτων δεδομένων:

```moonbit
// Δημιουργία αποθήκης εγγραφής βάσει υποδείγματος χωρητικότητας· διαδοχική εγγραφή αναγνωριστικού, μήκους κενού χώρου και φορτίου
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Σταδιακή ανάγνωση πεδίων και οριοθετητών γραμμών με ολισθαίνουσα αποθήκη ανάγνωσης
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Περιγραφή διεπαφής

### Αποθήκη εγγραφής

- `ByteBuf(capacity?)`: Δημιουργία αποθήκης εγγραφής με προαιρετική αρχική χωρητικότητα
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Ρωτήσεις για αριθμό γραμμένων byte, χωρητικότητα υποκείμενου αποθεματικού και `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Επαναχρησιμοποιήση αποθήκης, προσαρμογή μήκους ή συρρίκνωση κατά την ανενεργία
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Πρόσθεση μονού byte, τμήματος σταθερού μήκους, `BytesView`, κειμένου UTF-8 και δεκαδικού ακεραίου χωρίς κατανομή μνήμης
- `utf8_byte_length(text)`: Υπολογισμός μήκους UTF-8 συμβατού με τα byte του `write_string_utf8` χωρίς κατανομή μνήμης
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Πρόσθεση ακεραίων little-endian και επιστροφή στο αρχικό σημείο
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Πρόσθεση ακεραίων big-endian και επιστροφή στο αρχικό σημείο
- `view()` / `to_bytes()`: Επιστροφή `BytesView` χωρίς αντιγραφή για το γραμμένο εύρος ή εξαγωγή αμετάβλητου `Bytes`

### Ολισθαίνουσα αποθήκη ανάγνωσης

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Δημιουργία αποθήκης ροής ανάγνωσης με σταθερή χωρητικότητα και όριο επαναφοράς κατά την ανενεργία
- `push(chunk)` / `consume(n)` / `clear()`: Πρόσθεση τμημάτων, προώθηση παραθύρου κατανάλωσης και συρρίκνωση στη σταθερή χωρητικότητα όταν η κατανάλωση μηδενίζεται μετά από υπερβή
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Ρωτήσεις για το μη διαβεσμένο παράθυρο, υποστήριξη ανάγνωσης μέσω δείκτη, τμηματοποίηση προβολής χωρίς αντιγραφή και εξαγωγή byte
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Ανάγνωση ακεραίων big-endian και little-endian χωρίς αντιγραφή
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Ανάλυση δεκαδικών ASCII ακεραίων με πρόσημο και έλεγχος υπερχείλισης βάσει SWAR χωρίς κατανομή μνήμης
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Έλεγχος ASCII χωρίς αντιγραφή, σύγκριση αγνοώντας πεζά-κεφαλαία και αποκωδικοποίηση συμβολοσειράς
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Αναζήτηση θέσης μονού byte, CRLF και οριοθέτη κενής γραμμής

### Εργαλεία σταθερής αποθήκης και μετατροπής κειμένου σε byte

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Ανάγνωση ακεραίων σε συγκεκριμένη μετατόπιση `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Απευθείας ανάγνωση/εγγραφή little-endian για `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Διευθύνουσα μετατροπή μεταξύ byte Latin-1 και μονο-γλυφίδων συμβολοσειρών JS

## Αξιολόγηση επιδόσεων

${ ./bench.md }

Πηγαίος κώδικας αξιολόγησης και σενάριο σχεδίασης διαγραμμάτων δείτε [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
