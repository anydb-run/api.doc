# crc

Libreria di controllo ridondante ciclico implementata interamente in MoonBit, con supporto simultaneo per i target Native, Wasm-GC, Wasm e JS.

Include CRC16-XMODEM, CRC16-CCITT-FALSE, nonché CRC32 e CRC32C ottimizzati tramite tabelle di ricerca parallele; fornisce inoltre un calcolatore incrementale a flusso e un'interfaccia di combinazione basata su matrici GF(2).

## Esempio d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Calcolo una tantum o calcolazione incrementale a blocchi con combinazione dei checksum:

```moonbit
// Calcolo una tantum di CRC16-XMODEM, CRC32 e CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Reset e riutilizzo dopo il calcolo incrementale a blocchi
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Combinazione dei checksum di due segmenti di dati senza necessità del testo originale
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmi e funzionalità

- Tutte le interfacce accettano `BytesView`; la lettura per frammenti non richiede copie.
- CRC32 e CRC32C adottano un ciclo principale basato su tabelle di ricerca a fette, elaborando più byte per iterazione per aumentare il throughput su grandi quantità di dati.
- `crc32_combine` e `crc32c_combine` si basano sull'elevazione rapida a potenza di matrici GF(2) per combinare i checksum dei segmenti in tempo logaritmico.

## Descrizione delle interfacce

### Checksum a sedici bit

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: calcolano una tantum il CRC16-XMODEM di uno slice di byte o di una stringa puramente ASCII (valore iniziale pari a tutti zeri, adatto per l'hashing degli slot di cluster).
- `crc16_ccitt(data)`: calcola una tantum il CRC16-CCITT-FALSE.
- `Crc16::xmodem()` / `Crc16::ccitt()`: costruiscono un calcolatore incrementale da utilizzare insieme a `update(chunk)`, `finalize()` e `reset()`.

### Checksum a trentadue bit

- `crc32(data)` / `crc32c(data)`: calcolano una tantum i checksum IEEE 802.3 e Castagnoli.
- `Crc32::ieee()` / `Crc32::castagnoli()`: costruiscono un calcolatore incrementale da utilizzare insieme a `update(chunk)`, `finalize()` e `reset()`.
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: combinano i checksum di due segmenti adiacenti nel checksum dei dati concatenati.

Il codice sorgente e i test sono disponibili in [crc](https://github.com/anydb-run/api/tree/main/crc).
