# icode-gen

Herramienta de línea de comandos para la generación estática de código de `anydb/icode`, que analiza los atributos externos `#icode.*` mediante la sintaxis oficial de `moonbitlang/parser` y genera código de codificación y decodificación sin reflexión.

## Instalación

```bash
moon install anydb/icode/icode-gen
```

Por defecto, se instala en `~/.moon/bin/icode-gen`.

## Uso desde la línea de comandos

Ejecute en el directorio raíz del proyecto o en un directorio especificado:

```bash
# Escanea el directorio actual y genera o actualiza los archivos *.icode.mbt
icode-gen

# Escanea únicamente el paquete o archivo especificado
icode-gen src/model.mbt lib/

# Comprueba si los archivos generados están actualizados (ideal para CI; si están obsoletos, devuelve un código de salida distinto de cero)
icode-gen --check
```

## Configuración y anotaciones

Configure `moon.pkg` en el directorio del paquete que utiliza `#icode.*` (los atributos de herramientas externas de dos fases no generan advertencias de forma nativa, por lo que no es necesario suprimir ninguna alerta del compilador):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` leerá automáticamente el `@alias` del archivo `moon.pkg` del directorio del paquete (valor predeterminado: `@icode`; si se importa directamente `"anydb/icode/lib"` sin alias, se usará `@lib`).

Anotaciones compatibles para tipos y campos:

- `#icode._`: genera tanto el codificador como el decodificador
- `#icode.encode` / `#icode.decode`: genera únicamente la lógica de codificación o de decodificación (se pueden indicar por separado o en combinación)
- `#icode.default` (aplicado a una estructura o a un campo final): permite rellenar los campos finales ausentes con `Default::default()` al decodificar datos antiguos
- `#icode.default(expr)` (aplicado a un campo): inicializa los campos ausentes con una expresión de valor predeterminado personalizada
- `#icode.skip`: omite la serialización y deserialización de este campo

## Reglas de escaneo de directorios

`icode-gen` solo procesa archivos de código fuente `.mbt` normales y omite los archivos `*.icode.mbt`, `*_test.mbt` y `*_wbtest.mbt`. Durante el escaneo, omite automáticamente los siguientes directorios de construcción, dependencias y ocultos, y no sigue los enlaces simbólicos para evitar errores causados por enlaces colgantes:

- Todos los directorios que comienzan por `.` (como `.git`, `.mooncakes`, `.repos` y `.agents`)
- Los directorios `_build`, `target`, `node_modules`, `doc`, `_tmpl` y los directorios de símbolos de depuración `*.dSYM`
