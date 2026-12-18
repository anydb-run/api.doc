# buf

Libreria per buffer di byte estensibili con zero-copy, lettura a flusso con finestra scorrevole e lettura/scrittura di interi in little-endian e big-endian, con supporto per i target Native, Wasm-GC, Wasm e JS.

Utilizza `FixedArray[Byte]` come storage contiguo sottostante: il lato scrittura, `ByteBuf`, fornisce la scrittura inline di interi e la sovrascrittura in loco; il lato lettura, `ReadBuf`, offre una finestra scorrevole con tempo lineare ammortizzato e la ricerca con zero-copy di interi, ASCII, UTF-8 e delimitatori di riga, riducendo inoltre la memoria restituita quando il buffer risulta inattivo.

## Esempio d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Utilizzare `ByteBuf` per assemblare un messaggio binario e sovrascriverne la lunghezza, quindi utilizzare `ReadBuf` per analizzare il pacchetto dati in modalità streaming:

```moonbit
// Crea un buffer di scrittura in base alla capacità indicata e scrive in sequenza l'identificatore, lo spazio riservato per la lunghezza e il payload
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Utilizza un buffer di lettura scorrevole per leggere incrementalmente i campi e i delimitatori di riga
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Descrizione delle interfacce

### Buffer di scrittura

- `ByteBuf(capacity?)`: crea un buffer di scrittura con una capacità iniziale opzionale
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: restituiscono rispettivamente il numero di byte scritti, la capacità sottostante e il `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: riutilizzano il buffer, ne regolano la lunghezza o ne riducono la capacità quando risulta inattivo
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: aggiungono un singolo byte, un frammento di array a lunghezza fissa, un `BytesView`, un testo UTF-8 e un intero decimale senza allocazione
- `utf8_byte_length(text)`: calcola senza allocazione la lunghezza UTF-8 corrispondente ai byte scritti da `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: aggiungono interi in little-endian e ne permettono la sovrascrittura in loco
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: aggiungono interi in big-endian e ne permettono la sovrascrittura in loco
- `view()` / `to_bytes()`: restituiscono un `BytesView` con zero-copy dell'intervallo già scritto oppure esportano un `Bytes` immutabile

### Buffer di lettura scorrevole

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: crea un buffer di lettura a flusso con una capacità persistente e un limite massimo per il recupero in caso di inattività
- `push(chunk)` / `consume(n)` / `clear()`: aggiungono frammenti, spostano in avanti la finestra di consumo e, una volta esaurito il contenuto consumato, riducono la capacità riportandola a quella persistente
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: interrogano la finestra non letta, consentono la lettura tramite indice, la creazione di viste con zero-copy e l'estrazione di byte
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: leggono interi in big-endian e little-endian senza copia
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: analizzano senza allocazione interi ASCII decimali con segno tramite SWAR, effettuando anche la verifica dell'overflow
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: effettuano con zero-copy verifiche ASCII, confronti case-insensitive e decodifica di stringhe
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: localizzano un singolo byte, le sequenze CRLF e le righe vuote

### Strumenti per buffer fissi e conversione di byte di testo

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: leggono interi presenti a un offset specificato in un `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: operazioni dirette di lettura e scrittura in little-endian su `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: conversioni bidirezionali tra byte Latin-1 e stringhe JS a byte singolo

## Valutazione delle prestazioni

${ ./bench.md }

Il codice sorgente per la valutazione e gli script per la generazione dei grafici sono disponibili in [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
