# color

Βιβλιοθήκη μετατροπής χρωματικού χώρου BT.601 και διγραμμικής επιπρόσθισης χρωματικότητας για κωδικοποίηση-αποκωδικοποίηση εικόνων, με εγγραφή ARMv8 NEON και x86_64 AVX2 / AVX-512 (κατά τη λειτουργία Native), Wasm SIMD128 και αναζήτηση LUT χωρίς κλάδο (Wasm-GC / JS), με πλήρη ταυτότητα βητών σε κάθε στόχο.

Περιλαμβάνει μετατροπή RGB8 / RGBA8 σε YUV420 ευθυγραμμισμένη με μακρο-μπλοκ (`rgb_to_yuv420`, `rgba_to_yuv420`), διγραμμική επιπρόσθιση χρωματικότητας πλήρους πλαισίου YUV420 και σειρική ανάκτηση RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), καθώς και εργαλεία κοπής κορεσμού και υπολογισμού φωτεινότητας.

## Παράδειγμα χρήσης

Εισαγωγή στο `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Κωδικοποίηση εικόνας RGB8 σε επιφάνειες YUV420, με επακόλουθη επιπρόσθιση και ανάκτηση σε RGBA8:

```moonbit
// Προετοιμασία εισόδου RGB8 και επιφάνειες εξόδου Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Μετατροπή RGB8 και συμπλήρωση επιφανειών YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Ανάκτηση πιξέλ RGBA8 με διγραμμική επιπρόσθιση χρωματικότητας (το Alpha συμπληρώνεται με 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Περιγραφή διαδραστικού

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: κοπή κορεσμού ακέραιου τύπου σε `[0, 255]`, καθώς και υπολογισμός φωτεινότητας BT.601 studio-swing για ένα πιξέλ
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: μετατροπή συμπαγούς ή με βήμα RGB8 / RGBA8 σε επιφάνειες Y/U/V με συμπλήρωση ακμής μακρο-μπλοκ
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: διγραμμική επιπρόσθιση χρωματικότητας πλήρους πλαισίου YUV420 σε RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: ροϊκή επιπρόσθιση ανά σειρά με χρήση κάθετου χρωματικού πλαισίου, ανάκτηση RGB8 / RGBA8

## Βαθμολόγηση απόδοσης

${ ./bench.md }

Ο πηγαίος κώδικας αξιολόγησης και τα σενάρια σχεδίασης διαγραμμάτων βρίσκονται στο [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
