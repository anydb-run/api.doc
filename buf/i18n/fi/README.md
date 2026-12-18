# buf

Nollakopioinnin laajennuskelpoinen tavupuskuri, liukuva virtauslukupuskuri sekä iso- ja pienipäivityksen kokonaislukujen luku- ja kirjoituskirjasto. Tukee Native-, Wasm-GC-, Wasm- ja JS-käännöstavoitteita.

Käyttää `FixedArray[Byte]`-rakennetta pohjana jatkuvaa muistia varten. Kirjoituspuolen `ByteBuf` tukee inline-kokonaislukujen kirjoittamista ja paikalla täydittämistä. Lukupuolen `ReadBuf` tarjoaa amortoituna lineaari-aikana toimivan liukuvuon sekä nollakopion perusteen lukujen, ASCII:n, UTF-8:n ja rivierottimien hakuun, ja pienentää kapasiteettia muistin palauttamiseksi välirauhan aikana.

## Käyttöesimerkki

Ota käyttöön tiedostossa `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Kokoa binääriviesti `ByteBuf`-puskurilla ja täytä pituus jälkikäteen, ja jäsennä datapaketit suoratoistona `ReadBuf`-puskurilla:

```moonbit
// Luo kirjoituspuskurin kapasiteettivihjeen mukaan ja kirjoita peräkkäin tunniste, pituuden väliaikainen paikka ja kuorma
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Käytä liukuvaa lukupuskuria lukemaan kenttiä ja rivierottimia inkrementaalisesti
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Rajapintojen kuvaus

### Kirjoituspuskuri

- `ByteBuf(capacity?)`: Luo kirjoituspuskurin valinnaisen alkukapasiteetin mukaan
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Kysy kirjoitetun tavujen määrä, pohjakapasiteetti ja `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Käytä puskuria uudelleen, muuta pituutta tai pienennä kapasiteettia ollessaan tyhjillään
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Lisää yksittäinen tavu, kiinteän pituuden taulun osa, `BytesView`, UTF-8-teksti ja muistiallokaatiota vaaton kymmenkantainen kokonaisluku
- `utf8_byte_length(text)`: Laskee muistiallokaatiota vaatomatta UTF-8-pituuden, joka vastaa `write_string_utf8`-kirjoituksen tavumäärää
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Pienipäivityksen kokonaislukujen lisäys ja paikalla täyttäminen
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Isopäivity
- `view()` / `to_bytes()`：Palauttaa kirjoitetun alueen nollakopiointisen `BytesView`-näkymän tai vie muuttumattoman `Bytes`

### Liukuva lukupuskuri

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Luo streamauslukupuskurin, jossa on pysyvä kapasiteetti ja vapaa-ajan palautuksen yläraja
- `push(chunk)` / `consume(n)` / `clear()`: Lisää palasia, siirtää kulutusikkunaa eteenpäin ja supistaa kapasiteetin takaisin pysyvälle tasolle, kun kulutus nollautuu ylimittäytyksen jälkeen
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Kyselyt lukemattomalle ikkunalle, indeksilukutuki, nollakopioitumaton näkökulmaviilu ja tavun poiminta
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Kopioitumaton big-endian- ja little-endian-kokonaislukujen luku
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-pohjainen nollamääräinen merkillisen desimaali-ASCII-kokonaisluku analyysi alikappaleen tarkistuksella
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Nollakopioitumaton ASCII-tarkistus, kirjainkokoa huomiotta jättävä vertailu ja merkkijonon koodinpurku
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Yksittäisen tavun, CRLF:n ja tyhjän rivin erottimen sijainnin haku

### Kiinteän puskurin ja tekstin tavumuuntojen työkalut

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Lukeminen `BytesView`:n osoitetulta siirtymältä
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]`:lle suunnattu little-endian-suora luku ja kirjoitus
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1-tavujen ja yksitavuisen JS-merkkijonon kaksisuuntainen muunnos

## Suorituskykymittaus

${ ./bench.md }

Tuotantotestin lähdekoodi ja piirto-ohjelmat löytyvät osoitteesta [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
