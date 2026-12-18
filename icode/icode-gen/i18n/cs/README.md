# icode-gen

Nástroj pro generování statického kódu z příkazové řádky `anydb/icode` na základě oficiální syntaxe `moonbitlang/parser` analyzuje externí atributy `#icode.*` a generuje kód pro kódování a dekódování bez použití reflexe.

## Instalace

```bash
moon install anydb/icode/icode-gen
```

Ve výchozím nastavení se nainstaluje do `~/.moon/bin/icode-gen`.

## Použití z příkazového řádku

Spusťte v kořenovém adresáři projektu nebo v určeném adresáři:

```bash
# Prohledá aktuální adresář a vytvoří nebo aktualizuje soubory *.icode.mbt
icode-gen

# Prohledá pouze určený balíček nebo soubor
icode-gen src/model.mbt lib/

# Zkontroluje, zda jsou vygenerované soubory aktuální (vhodné pro CI; při zastaralosti vrátí nenulový ukončený kód)
icode-gen --check
```

## Konfigurace a anotace

V adresáři balíčku, který používá `#icode.*`, nakonfigurujte `moon.pkg` (dvoudílné externí nástrojové atributy přirozeně nevyvolávají žádná upozornění, není tedy třeba potlačovat varování kompilátoru):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` automaticky přečte `@alias` ze souboru `moon.pkg` v adresáři balíčku (ve výchozím nastavení `@icode`; pokud je přímo importován `"anydb/icode/lib"` bez aliasu, použije se `@lib`).

Podporované anotace typů a polí:

- `#icode._`: Současně generuje kódovač i dekóder
- `#icode.encode` / `#icode.decode`: Generuje pouze logiku pro kódování nebo pouze pro dekódování (lze je označit samostatně i kombinovaně)
- `#icode.default` (označeno u struktury nebo posledního pole): Umožňuje při dekódování starých dat doplnit chybějící koncová pole pomocí `Default::default()`
- `#icode.default(expr)` (označeno u pole): Chybějící pole se inicializuje vlastním výrazem pro výchozí hodnotu
- `#icode.skip`: Přeskočí serializaci i deserializaci tohoto pole

## Pravidla prohledávání adresářů

`icode-gen` zpracovává pouze běžné zdrojové soubory `.mbt` a přeskakuje soubory `*.icode.mbt`, `*_test.mbt` a `*_wbtest.mbt`. Při prohledávání se automaticky přeskakují následující adresáře pro sestavování, závislosti a skryté adresáře, a symbolické odkazy se nedodržují, aby se předešlo chybám způsobeným neplatnými odkazy:

- Všechny adresáře začínající tečkou (např. `.git`, `.mooncakes`, `.repos`, `.agents`)
- Adresáře `_build`, `target`, `node_modules`, `doc`, `_tmpl` a adresáře ladících symbolů `*.dSYM`
