# icode-gen

`anydb/icode` je orodje za generiranje statične kode iz ukazne vrstice, ki na podlagi uradne slovnice `moonbitlang/parser` analizira zunanje lastnosti `#icode.*` in ustvari kodo za kodiranje in dekodiranje brez refleksije.

## Namestitev

```bash
moon install anydb/icode/icode-gen
```

Privzeto se namesti v `~/.moon/bin/icode-gen`.

## Uporaba iz ukazne vrstice

Izvedite v korenski imeniku projekta ali v določenem imeniku:

```bash
# Skenirajte trenutni imenik ter ustvarite ali posodobite datoteke *.icode.mbt
icode-gen

# Skenirajte samo določen paket ali datoteko
icode-gen src/model.mbt lib/

# Preverite, ali so ustvarjene datoteke najnovejše (primerno za CI; če so zastarele, se vrne koda izhoda, ki ni nič)
icode-gen --check
```

## Konfiguracija in pripombe

V imeniku paketa, ki uporablja `#icode.*`, konfigurirajte `moon.pkg` (dvodelne lastnosti zunanjih orodij po naravi ne sprožajo opozoril, zato ni treba onemogočati nobenih opozoril prevajalnika):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` samodejno prebere `@imeno` iz `moon.pkg` v imeniku paketa (privzeto je `@icode`; če je neposredno uvožen `"anydb/icode/lib"` brez nadimka, se uporabi `@lib`).

Podprte vrste in pripombe za polja:

- `#icode._`: hkrati ustvari kodirnik in dekodirnik
- `#icode.encode` / `#icode.decode`: ustvari samo logiko za kodiranje oziroma dekodiranje (oznaki se lahko uporabljata ločeno ali skupaj)
- `#icode.default` (nastavi se na strukturo ali zadnje polje): omogoča, da se ob dekodiranju starih podatkov manjkajoča zadnja polja zapolnijo z `Default::default()`
- `#icode.default(expr)` (nastavi se na polje): manjkajoče polje se inicializira z uporabniško določenim privzetim izrazom
- `#icode.skip`: preskoči serializacijo in deserializacijo tega polja

## Pravila skeniranja imenikov

`icode-gen` obravnava samo običajne izvorne datoteke `.mbt` ter preskoči `*.icode.mbt`, `*_test.mbt` in `*_wbtest.mbt`. Med skeniranjem samodejno preskoči naslednje imenike za gradnjo, odvisnosti in skrite imenike ter ne sledi simbolnim povezavam, da bi se izognil napakam zaradi nedosegljivih povezav:

- Vsi imeniki, katerih ime se začne z `.` (kot so `.git`, `.mooncakes`, `.repos`, `.agents`)
- Imeniki `_build`, `target`, `node_modules`, `doc`, `_tmpl` ter imeniki s simboli za odpravo napak `*.dSYM`
