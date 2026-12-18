# buf

Kopiarik gabeko, eskalagarriko byte-bufferak, irakurketa-buferra korronteko eta bi endianness-ko zenbaki-osoen irakurketa/idazketa liburutegia; Native, Wasm-GC, Wasm eta JS helburuak batera onartzen ditu.

`FixedArray[Byte]` erabiltzen du azpiko bilteguratze jarraitu gisa; idazketa-aldeko `ByteBuf`-k lerroko zenbaki-osoen idazketa eta jatorrizko posizioan berridazketa eskaintzen du; irakurketa-aldeko `ReadBuf`-k, berriz, tarteka lineal denbora duen leiho korapilatsua eta kopiarik gabeko zenbaki-osoen, ASCII, UTF-8 eta lerro-sailkarien bilaketa eskaintzen ditu, eta aktiborik ez dagoenean tamaina murriztu eta memoria itzultzen du.

## Erabilera-adibidea

Sartu `moon.pkg`-an:

```moonbit
import {
  "anydb/api/buf",
}
```

Erabili `ByteBuf` mezu binarioak osatzeko eta luzera jatorrizko lekuan berridatzeko, eta erabili `ReadBuf` datu-paketeak estrimuan analisatzeko:

```moonbit
// Edukiera-iradokizunaren arabera sortu idazketa-buferra, eta idatzi identifikatzailea, leku-markaren luzera eta karga erabilgarria ondoko ordenean
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Erabili irakurketa-buferra korapilatsua atalak eta lerro-sailkariak pixkanaka irakurtzeko
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Interfazeen deskribapena

### Idazketa-buferra

- `ByteBuf(capacity?)`: Hasierako edukiera aukerakoaren arabera idazketa-buferra sortzen du
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Idatzitako byte-kopurua, azpiko edukiera eta `FixedArray[Byte]` kontsultatzen ditu
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Buferra bererabiltzen du, luzera doitzeko edo aktiborik ez dagoenean tamaina murrizteko
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Byte bakarra, luzera finkoko arrayaren zatia, `BytesView` bat, UTF-8 testua eta banaketa gabeko hamarnaka zenbaki-oso bat gehitzen ditu
- `utf8_byte_length(text)`: `write_string_utf8`-ek idatziko lukeen byte-kopuru bera ematen duen UTF-8 luzera kalkulatzen du, banaketa gabe
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Endianness txikiko zenbaki-osoak gehitzen ditu eta jatorrizko posizioan berridazten ditu
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Endianness handiko zenbaki-osoak gehitzen ditu eta jatorrizko posizioan berridazten ditu
- `view()` / `to_bytes()`: Idatzitako tarteko kopiarik gabeko `BytesView` bat itzultzen du edo `Bytes` aldaezin bat esportatzen du

### Irakurketa-buferra korapilatsua

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Edukiera iraunkorra eta aktiborik ez dagoenean berreskuratzeko muga dituen irakurketa-buferra korrontekoa sortzen du
- `push(chunk)` / `consume(n)` / `clear()`: Zatiak gehitzen ditu, kontsumo-leihoa aurrera mugitzen eta, muga gainditu ondoren kontsumoa zerora iristean, edukira iraunkorrera itzultzen da tamaina murriztuz
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Irakurri gabeko leihoa kontsultatzen du, indize-bidezko irakurketa, kopiarik gabeko ikuspegi-zatiak eta byte-ekstrakzioa onartzen ditu
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Endianness handiko eta txikiko zenbaki-osoak kopiarik gabe irakurtzen ditu
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR oinarritzat hartu eta banaketa gabeko ASCII hamarnaka zenbaki-oso sinatuak analizatzen ditu, gaindipen egiaztapenarekin
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Kopiarik gabeko ASCII egiaztapena, maiuskula-minuskula alde batera utzizko konparazioa eta kateen deskodifikazioa egiten ditu
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Byte bakarraren, CRLF-ren eta lerro hutseko bereizgarrien kokapena bilatzen du

### Buferra finkoak eta testu-byte bihurketarako tresnak

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` bateko desplazamendu zehatz bateko zenbaki-osoak irakurtzen ditu
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]`-etarako endianness txikiko zuzeneko irakurketa-idazketa
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 byteak eta byte bakarreko JS kateak bi noranzkoetan bihurtzen ditu

## Errendimendu-ebaluazioa

${ ./bench.md }

Balorazio-kodearen iturburua eta irudiak sortzeko scriptak [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) direktorioan daude.
