# buf

Knjižnica za skalabilne bajtne međuspreme s nultim kopiranjem, klizno strujno čitanje te čitanje i zapisivanje cijelih brojeva u little-endian i big-endian formatu, uz podršku za ciljeve Native, Wasm-GC, Wasm i JS.

Kao temelj za kontinuirano pohranjivanje koristi `FixedArray[Byte]`. Na strani pisanja `ByteBuf` omogućuje ugrađeno zapisivanje cijelih brojeva i popunjavanje na mjestu, dok na strani čitanja `ReadBuf` pruža klizni prozor s amortiziranim linearnim vremenom te pretraživanje cijelih brojeva, ASCII-ja, UTF-8-a i razdjelnika redaka bez kopiranja. Kada je međuspremnik neaktivan, smanjuje se i vraća memorija.

## Primjer upotrebe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Upotrijebiti `ByteBuf` za sastavljanje binarne poruke i naknadno popuniti duljinu, a `ReadBuf` za strujno parsiranje paketa podataka:

```moonbit
// Stvoriti međuspremnik za pisanje prema zadanoj kapaciteti te redom zapisati oznaku, rezerviranu duljinu i korisni podatak
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Upotrijebiti klizni međuspremnik za čitanje za postupno čitanje polja i razdjelnika redaka
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Opis sučelja

### Međuspremnik za pisanje

- `ByteBuf(capacity?)`: Stvara međuspremnik za pisanje s opcionalnom početnom kapacitetom
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Vraćaju broj zapisanih bajtova, temeljnu kapacitetu i `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: ponovna uporaba predmemorije, prilagodba duljine ili smanjenje u praznom stanju
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: dodavanje jednog bajta, fragmenta fiksnog niza, `BytesView`, UTF-8 teksta i dekadskog cijelog broja bez dodjele memorije
- `utf8_byte_length(text)`: izračunavanje duljine UTF-8 bez dodjele memorije, jednake byte broju u `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: dodavanje malokrajnih cijelih brojeva i popunjavanje na mjestu
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: dodavanje velikokrajnih cijelih brojeva i popunjavanje na mjestu
- `view()` / `to_bytes()`: vraćanje `BytesView` bez kopiranja za zapisani raspon ili izvoz nepromjenjivih `Bytes`

### Klizna predmemorija za čitanje

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: izrada strujne predmemorije za čitanje s trajnim kapacitetom i gornjom granicom oslobađanja pri neaktivnosti
- `push(chunk)` / `consume(n)` / `clear()`: dodavanje dijelova, pomak prozora potrošnje naprijed te smanjenje na trajni kapacitet nakon što potrošnja premaši granicu i postane nula
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: upit nepročitanih prozora, podrška čitanja po indeksu, presjek prikaza bez kopiranja i izdvajanje bajtova
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: čitanje velikokrajnih i malokrajnih cijelih brojeva bez kopiranja
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: analiza predznakovnih dekadskih ASCII cijelih brojeva bez dodjele memorije na temelju SWAR-a s provjerom prelijeva
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: provjera ASCII-ja bez kopiranja, usporedba bez obzira na veličinu slova i dekodiranje niza
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: traženje pozicija odvajanja jednog bajta, CRLF-a i praznog retka

### Alati za fiksnu predmemoriju i pretvorbu bajtova teksta

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：čitanje cijelog broja na zadanom pomaku u `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：izravno čitanje i zapisivanje u malom krajnom reduku za `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：dvosmjerna konverzija između Latin-1 bajtova i jednobajtnih JS nizova

## Procjena performansi

${ ./bench.md }

Izvorni kod procjene i skripte za crtanje grafikonâ nalaze se u [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
