# icode/lib

Libreria core di serializzazione e deserializzazione binaria a colonne per MoonBit, pensata per i target Native (LLVM) e Wasm-GC.

I campi dello stesso tipo vengono riorganizzati e compressi per colonne, bilanciando dimensioni ridotte e alto throughput, e mantenendo il protocollo little-endian di rete coerente con la versione Rust di `icode`.

## Valutazione delle prestazioni

${ ./bench.md }

## Esempi di installazione e utilizzo

Installare le dipendenze e lo strumento di generazione del codice:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importare il runtime in `moon.pkg` (`#icode.*` appartiene allo spazio dei nomi degli attributi degli strumenti esterni di MoonBit, zero avvisi dal compilatore):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Aggiungere il marcatore `#icode._` a una struct o a un enum, eseguire `icode-gen` per generare il codice di codifica/decodifica `*.icode.mbt` e chiamarlo direttamente:

```moonbit
// Codifica e decodifica dirette
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Riutilizzo del buffer di output per ridurre le allocazioni di memoria
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Limite personalizzato della lunghezza di decodifica (per prevenire input malevoli e malformati)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Interfacce principali

- `encode`: serializza un valore che implementa `Encode` in un flusso di byte deterministico in ordine little-endian
- `encode_with_out`: serializza riutilizzando un buffer `Out`
- `decode`: decodifica un valore che implementa `Decode` utilizzando il limite predefinito; in caso di errore lancia `IcodeError`
- `decode_with_limit`: decodifica utilizzando un limite personalizzato per la lunghezza delle colonne
- `Out::new` / `Out::clear`: creano e azzerano un buffer di codifica riutilizzabile
- `IcodeError`: enum degli errori di decodifica (inclusi superamento del limite, codifica malformata, fallimento della validazione UTF-8, chiavi duplicate, ecc.)
