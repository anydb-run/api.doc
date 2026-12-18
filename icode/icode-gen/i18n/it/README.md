# icode-gen

Lo strumento da riga di comando per la generazione statica di codice di `anydb/icode` analizza le proprietà esterne `#icode.*` basandosi sul parser ufficiale della sintassi `moonbitlang/parser` e genera codice di codifica/decodifica senza reflection.

## Installazione

```bash
moon install anydb/icode/icode-gen
```

Per impostazione predefinita viene installato in `~/.moon/bin/icode-gen`.

## Utilizzo da riga di comando

Esegui nella directory radice del progetto o in una directory specificata:

```bash
# Scansiona la directory corrente e genera o aggiorna i file *.icode.mbt
icode-gen

# Scansiona solo il pacchetto o i file specificati
icode-gen src/model.mbt lib/

# Verifica se i file generati sono aggiornati (adatto a CI; se obsoleti restituisce un codice di uscita diverso da zero)
icode-gen --check
```

## Configurazione e annotazioni

Nella directory del pacchetto che utilizza `#icode.*`, configurare `moon.pkg` (le proprietà degli strumenti esterni a due segmenti non generano alcun avviso per impostazione predefinita, quindi non è necessario disattivare alcun warning del compilatore):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` legge automaticamente l'`@alias` presente in `moon.pkg` della directory del pacchetto (valore predefinito `@icode`; se si importa direttamente `"anydb/icode/lib"` senza alias viene usato `@lib`).

Annotazioni per tipi e campi supportate:

- `#icode._`: genera sia il codificatore che il decodificatore
- `#icode.encode` / `#icode.decode`: genera solo la logica di codifica o solo quella di decodifica (le annotazioni possono essere usate singolarmente o in combinazione)
- `#icode.default` (applicato a una struct o a un campo finale): consente di riempire i campi finali mancanti durante la decodifica di dati obsoleti tramite `Default::default()`
- `#icode.default(expr)` (applicato a un campo): inizializza i campi mancanti con un'espressione predefinita personalizzata
- `#icode.skip`: salta la serializzazione e la deserializzazione di questo campo

## Regole di scansione delle directory

`icode-gen` elabora solo i file sorgente `.mbt` ordinari, ignorando `*.icode.mbt`, `*_test.mbt` e `*_wbtest.mbt`. Durante la scansione salta automaticamente le seguenti directory di build, dipendenze e nascoste, e non segue i link simbolici per evitare errori da link pendenti:

- Tutte le directory che iniziano con `.` (ad esempio `.git`, `.mooncakes`, `.repos`, `.agents`)
- Le directory `_build`, `target`, `node_modules`, `doc`, `_tmpl` e quelle di simboli di debug `*.dSYM`
