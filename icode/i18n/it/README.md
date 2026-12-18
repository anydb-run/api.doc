# anydb/icode

Libreria di serializzazione e deserializzazione binaria a colonne per MoonBit, orientata ai target duali Native (LLVM) e Wasm-GC, con interoperabilità byte-per-byte sul protocollo wire little-endian rispetto alla versione Rust di `icode` e alla versione JS di `@i18n.site/icode`.

Le omogenee sono riorganizzate per colonna; si combinano compressione a bit, patching eccezioni PFOR, dizionario segmentato per stringhe e canali v128 SIMD / scalari, per bilanciare alto throughput e bassa dimensione codificata.

## Installazione e configurazione

Aggiungere la dipendenza di runtime al progetto e installare l'outil da riga di comando per la generazione del codice:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Nella directory del pacchetto che richiede codifica/decodifica, configurare `moon.pkg` (utilizzando lo spazio dei nomi degli attributi per strumenti esterni di MoonBit `#icode.*`; il compilatore non produce avvisi e non è necessario disabilitare alcuna segnalazione):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Inizio rapido

Annotare la struct o l'enum con `#icode._` (oppure annotare separatamente `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Eseguire `icode-gen` per generare il codice di codifica e decodifica `*.icode.mbt` nella stessa directory (in modalità di verifica CI, usare `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Serializzare o deserializzare direttamente nel codice di business:

```moonbit
// Codifica e decodifica diretta
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Riutilizzare il buffer di output per ridurre le allocazioni di memoria
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Limite di lunghezza personalizzato per la decodifica (protezione da input malevoli deformi)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Composizione dei moduli

- `anydb/icode/lib`: runtime binario a colonne di base (`Encode`, `Decode`, `Out`, `IcodeError`, decodificatori di compressione SIMD e scalari)
- `anydb/icode/ast`: libreria di analisi sintattica e generazione di codice per la sintassi `#icode.*` basata su `moonbitlang/parser`
- `anydb/icode/icode-gen`: strumento esecutivo indipendente di generazione del codice `icode-gen`, che scansiona il codice sorgente e genera `*.icode.mbt`

## Benchmark delle prestazioni

Sulla base di quattro gruppi di benchmark (`log`, `mesh`, `minecraft_savedata`, `mk48`), confronto tra il `moonbitlang/protobuf` ufficiale e `@json` su Native (Apple M2 Max) e Wasm-GC (moonrun release):

- Rispetto a `moonbitlang/protobuf`: throughput medio geometrico di serializzazione su entrambi i target in aumento di 16,5x (31,0x per Native, 8,8x per Wasm-GC), deserializzazione in aumento di 10,8x (8,9x per Native, 13,0x per Wasm-GC), riduzione della dimensione originale del 57,5%
- Rispetto a `core/json`: throughput medio geometrico di serializzazione su entrambi i target in aumento di 23,6x (33,1x per Native, 16,8x per Wasm-GC), deserializzazione in aumento di 28,8x (26,7x per Native, 31,1x per Wasm-GC), riduzione della dimensione originale dell'87,6%

![Confronto del throughput di serializzazione e deserializzazione di MoonBit (Native e Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Confronto della dimensione di codifica di MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
