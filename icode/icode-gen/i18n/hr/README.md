# icode-gen

`anydb/icode` je alat za generiranje statičkog koda iz naredbenog retka koji, na temelju službene sintakse `moonbitlang/parser`, parsira vanjske atribute `#icode.*` i generira kod za kodiranje i dekodiranje bez refleksije.

## Instalacija

```bash
moon install anydb/icode/icode-gen
```

Zadano se instalira u `~/.moon/bin/icode-gen`.

## Uporaba iz naredbenog retka

Izvršite u korijenskom direktoriju projekta ili u navedenom direktoriju:

```bash
# Skeniraj trenutačni direktorij te generiraj ili ažuriraj datoteke *.icode.mbt
icode-gen

# Skeniraj samo navedeni paket ili datoteke
icode-gen src/model.mbt lib/

# Provjeri jesu li generirane datoteke ažurne (prikladno za CI; ako su zastarjele, vraća kod izlaza različit od nule)
icode-gen --check
```

## Konfiguracija i anotacije

U direktoriju paketa u kojem se koriste `#icode.*` konfigurirajte `moon.pkg` (dvodijelni vanjski atribute alata prirodno ne generiraju upozorenja pa nije potrebno onemogućavati nikakva upozorenja kompilatora):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` automatski čita `@alias` iz datoteke `moon.pkg` u direktoriju paketa (zadano je `@icode`; ako se `"anydb/icode/lib"` uvozi izravno bez aliasa, upotrebljava se `@lib`).

Podržane anotacije za tipove i polja:

- `#icode._`: istodobno generira kod za kodiranje i dekodiranje
- `#icode.encode` / `#icode.decode`: generira samo logiku kodiranja ili samo logiku dekodiranja (oznake se mogu navesti zasebno ili u kombinaciji)
- `#icode.default` (navodi se na strukturi ili završnom polju): omogućuje da se pri dekodiranju starih podataka nedostajuća završna polja popune pozivom `Default::default()`
- `#icode.default(expr)` (navodi se na polju): nedostajuće polje inicijalizira se prilagođenim zadanim izrazom
- `#icode.skip`: preskače serializaciju i deserializaciju tog polja

## Pravila skeniranja direktorija

`icode-gen` obrađuje samo obične izvorne datoteke `.mbt` te preskače `*.icode.mbt`, `*_test.mbt` i `*_wbtest.mbt`. Pri skeniranju automatski preskače sljedeće direktorije za izgradnju, ovisnosti i skrivene direktorije te ne slijedi simboličke poveznice kako bi izbjegao pogreške zbog nevaljanih poveznica:

- svi direktoriji koji počinju točkom (kao što su `.git`, `.mooncakes`, `.repos` i `.agents`)
- direktoriji `_build`, `target`, `node_modules`, `doc`, `_tmpl` te direktoriji s debugiranim simbolima `*.dSYM`
