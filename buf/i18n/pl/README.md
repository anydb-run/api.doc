# buf

Biblioteka rozszerzalnych buforów bajtowych zero-copy, buforów odczytu strumieniowego ze zsuwanym oknem oraz odczytu i zapisu liczb całkowitych w formacie little-endian i big-endian, obsługująca jednocześnie cele Native, Wasm-GC, Wasm i JS.

Jako bazową strukturę ciągłej pamięci wykorzystuje `FixedArray[Byte]`. Po stronie zapisu `ByteBuf` oferuje wstawianie liczb całkowitych inline oraz uzupełnianie danych w miejscu, a po stronie odczytu `ReadBuf` zapewnia zsuwane okno o amortyzowanym czasie liniowym oraz wyszukiwanie liczb całkowitych, znaków ASCII, UTF-8 i separatorów linii bez kopiowania danych. W stanie bezczynności bufor zmniejsza swój rozmiar i zwraca pamięć.

## Przykład użycia

Importuj w `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Użyj `ByteBuf` do składania komunikatu binarnego i uzupełniania długości, a `ReadBuf` do strumieniowego parsowania pakietów danych:

```moonbit
// Utwórz bufor zapisu zgodnie z podaną pojemnością, a następnie sekwencyjnie zapisz identyfikator, długość miejsca rezerwowego i dane
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Użyj bufora odczytu ze zsuwanym oknem do przyrostowego odczytywania pól i separatorów linii
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Opis interfejsu

### Bufor zapisu

- `ByteBuf(capacity?)`: Utwórz bufor zapisu z opcjonalną początkową pojemnością
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Sprawdź liczbę zapisanych bajtów, bazową pojemność oraz `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Odzyskaj bufor, dostosuj jego długość lub zmniejsz rozmiar w stanie bezczynności
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Dodaj pojedynczy bajt, fragment tablicy o stałej długości, `BytesView`, tekst UTF-8 oraz liczbę dziesiętną bez alokacji
- `utf8_byte_length(text)`: Bez alokacji oblicz długość UTF-8 zgodną z bajtami zapisanymi przez `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Dodawanie liczb całkowitych w formacie little-endian i uzupełnianie danych w miejscu
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Dodawanie liczb całkowitych w formacie big-endian i uzupełnianie danych w miejscu
- `view()` / `to_bytes()`: Zwróć `BytesView` bez kopiowania danych dla zapisanego zakresu lub wyeksportuj niezmienny `Bytes`

### Bufor odczytu ze zsuwanym oknem

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Utwórz bufor odczytu strumieniowego z utrzymywaną pojemnością oraz limitem zwalniania pamięci w stanie bezczynności
- `push(chunk)` / `consume(n)` / `clear()`: Dodaj nowe fragmenty, przesuń okno odczytu do przodu, a po przekroczeniu limitu i zerowaniu zużycia zmniejsz pojemność do wartości utrzymywanej
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Sprawdź nieprzeczytane okno, umożliw odczyt według indeksu, tworzenie widoków bez kopiowania danych oraz ekstrakcję bajtów
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Odczyt liczb całkowitych w formacie big-endian i little-endian bez kopiowania danych
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Analiza znaków ASCII reprezentujących liczby dziesiętne ze znakiem bez alokacji, oparta na instrukcjach SWAR, wraz z weryfikacją przepełnienia
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Sprawdzenie ASCII bez kopiowania danych, porównanie z ignorowaniem wielkości liter oraz dekodowanie tekstu
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Znajdź pozycję pojedynczego bajtu, sekwencji CRLF lub pustej linii

### Narzędzia do konwersji buforów stałych i tekstu na bajty

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Odczytaj liczbę całkowitą z określonego przesunięcia w `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Bezpośredni odczyt i zapis w formacie little-endian dla `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Dwukierunkowa konwersja między bajtami Latin-1 a jednoznakowymi ciągami znaków JS

## Ocena wydajności

${ ./bench.md }

Kod źródłowy testów i skrypty do tworzenia wykresów znajdują się w [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
