# icode-gen

A ferramenta de liña de comandos de xeración de código estático de `anydb/icode`, baseada no analizador sintáctico oficial de `moonbitlang/parser` para interpretar os atributos externos `#icode.*` e xerar código de codificación e decodificación sen reflexión.

## Instalación

```bash
moon install anydb/icode/icode-gen
```

Por defecto, instálase en `~/.moon/bin/icode-gen`.

## Uso desde a liña de comandos

Execútase no directorio raíz do proxecto ou nun directorio especificado:

```bash
# Analiza o directorio actual e xera ou actualiza os ficheiros *.icode.mbt
icode-gen

# Analiza unicamente o paquete ou os ficheiros especificados
icode-gen src/model.mbt lib/

# Comproba se os ficheiros xerados están actualizados (axeitado para CI; se caducaron, retorna un código de saída distinto de cero)
icode-gen --check
```

## Configuración e anotacións

Configure `moon.pkg` no directorio do paquete onde se usen `#icode.*` (os atributos de ferramenta externa de dous segmentos son innats e non xeran advertencias, polo que non é necesario suprimir ningún aviso do compilador):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` lée automaticamente o `@alias` no `moon.pkg` do directorio do paquete (por defecto, `@icode`; se se importa directamente `"anydb/icode/lib"` sen alias, utilízase `@lib`).

Anotacións admitidas para tipos e campos:

- `#icode._`: xera simultaneamente o codificador e o decodificador
- `#icode.encode` / `#icode.decode`: xera unicamente a lóxica de codificación ou de decodificación (pódense aplicar por separado ou combinados)
- `#icode.default` (aplicado a unha estrutura ou a un campo final): permite que, ao decodificar datos antigos, os campos finais ausentes se completen mediante `Default::default()`
- `#icode.default(expr)` (aplicado a un campo): os campos ausentes inícianse cunha expresión de valor por defecto personalizada
- `#icode.skip`: omite a serialización e a deserialización deste campo

## Regras de análise de directorios

`icode-gen` procesa unicamente ficheiros de código fonte `.mbt` normais e omite `*.icode.mbt`, `*_test.mbt` e `*_wbtest.mbt`. Durante a análise, omite automaticamente os seguintes directorios de compilación, dependencias e ocultos, e non segue os enlaces simbólicos para evitar erros por enlaces rotos:

- Todos os directorios que comezan por `.` (como `.git`, `.mooncakes`, `.repos` e `.agents`)
- Os directorios `_build`, `target`, `node_modules`, `doc`, `_tmpl` e os directorios de símbolos de depuración `*.dSYM`
