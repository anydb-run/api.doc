# icode-gen

L'eina de línia d'ordres per a la generació estàtica de codi de `anydb/icode`; analitza les propietats externes `#icode.*` mitjançant el paquet oficial de parseig sintàctic `moonbitlang/parser` i genera codi de codificació i descodificació sense reflexió.

## Instal·lació

```bash
moon install anydb/icode/icode-gen
```

Per defecte, s'instal·la a `~/.moon/bin/icode-gen`.

## Ús des de la línia d'ordres

Executeu-lo des del directori arrel del projecte o des d'un directori especificat:

```bash
# Escaneja el directori actual i genera o actualitza els fitxers *.icode.mbt
icode-gen

# Escaneja només el paquet o els fitxers especificats
icode-gen src/model.mbt lib/

# Comprova si els fitxers generats són actuals (adequat per a CI; si estan obsolets, retorna un codi de sortida diferent de zero)
icode-gen --check
```

## Configuració i anotacions

Al directori del paquet que fa servir `#icode.*`, configureu `moon.pkg` (les propietats d'eines externes de dues parts no generen cap avís de manera natural, de manera que no cal desactivar cap advertència del compilador):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` llegeix automàticament `@alias` del fitxer `moon.pkg` del directori del paquet (per defecte, `@icode`; si s'importa directament `"anydb/icode/lib"` sense cap àlies, utilitza `@lib`).

Anotacions admeses per a tipus i camps:

- `#icode._`: genera tant el codificador com el descodificador
- `#icode.encode` / `#icode.decode`: genera només la lògica de codificació o només la de descodificació (es poden indicar per separat o conjuntament)
- `#icode.default` (indicat en un struct o en un camp final): permet emplenar els camps finals absents amb `Default::default()` en descodificar dades antigues
- `#icode.default(expr)` (indicat en un camp): inicialitza els camps absents amb una expressió predeterminada personalitzada
- `#icode.skip`: omet la serialització i la deserialització d'aquest camp

## Regles d'escaneig de directoris

`icode-gen` només processa fitxers de codi font `.mbt` normals i omet `*.icode.mbt`, `*_test.mbt` i `*_wbtest.mbt`. Durant l'escaneig, omet automàticament els directoris de construcció, dependències i ocults següents, i no segueix enllaços simbòlics per evitar errors deguts a enllaços penjants:

- Tots els directoris que comencin per `.` (com ara `.git`, `.mooncakes`, `.repos` i `.agents`)
- Les carpetes `_build`, `target`, `node_modules`, `doc`, `_tmpl` i els directoris de símbols de depuració `*.dSYM`
