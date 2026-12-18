# icode-gen

Instrument CLI de generare statică de cod pentru `anydb/icode`; analizează atributele externe `#icode.*` cu parserul oficial `moonbitlang/parser` și generează cod de codificare/decodificare fără reflexie.

## Instalare

```bash
moon install anydb/icode/icode-gen
```

Se instalează implicit în `~/.moon/bin/icode-gen`.

## Utilizare în linia de comandă

Executați din directorul rădăcină al proiectului sau dintr-un director specificat:

```bash
# Scanează directorul curent și generează sau actualizează fișierele *.icode.mbt
icode-gen

# Scanează doar pachetul sau fișierul specificat
icode-gen src/model.mbt lib/

# Verifică dacă fișierele generate sunt la zi (potrivit pentru CI; returnează un cod de ieșire nenul dacă sunt expirate)
icode-gen --check
```

## Configurare și adnotări

În directorul pachetului care utilizează `#icode.*`, configurați `moon.pkg` (atributele externe în două etape nu generează avertismente, nu este necesară mascarea niciunui avertisment al compilatorului):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` va citi automat `@alias` din `moon.pkg` al directorului pachetului (implicit `@icode`; dacă se importă direct `"anydb/icode/lib"` fără alias, se folosește `@lib`).

Adnotări de tip și de câmpuri suportate:

- `#icode._`: generează simultan codificatorul și decodificatorul
- `#icode.encode` / `#icode.decode`: generează doar logica de codificare sau doar cea de decodificare (pot fi aplicate separat sau combinate)
- `#icode.default` (aplicat pe o structură sau pe un câmp final): permite completarea câmpurilor finale lipsă cu `Default::default()` la decodarea datelor vechi
- `#icode.default(expr)` (aplicat pe un câmp): inițializează câmpurile lipsă cu o expresie implicită personalizată
- `#icode.skip`: omite serializarea și deserializarea acestui câmp

## Reguli de scanare a directoarelor

`icode-gen` procesează doar fișierele sursă obișnuite `.mbt` și ignoră `*.icode.mbt`, `*_test.mbt` și `*_wbtest.mbt`. La scanare, omite automat următoarele directoare de build, dependențe și ascunse și nu urmează linkurile simbolice, pentru a evita erorile cauzate de linkuri suspendate:

- Toate directoarele care încep cu `.` (cum ar fi `.git`, `.mooncakes`, `.repos`, `.agents`)
- Directoarele `_build`, `target`, `node_modules`, `doc`, `_tmpl` și directoarele de simboluri de depanare `*.dSYM`
