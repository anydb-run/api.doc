# icode/lib

Biblioteca central de MoonBit para serialización y deserialización binaria columnar, orientada a los objetivos duales Native (LLVM) y Wasm-GC.

Los campos de igual tipo se reorganizan y comprimen por columnas, equilibrando tamaño reducido y alto rendimiento, y manteniendo el protocolo de línea little-endian consistente con la versión de Rust de `icode`.

## Evaluación de rendimiento

${ ./bench.md }

## Ejemplos de instalación y uso

Instale las dependencias y la herramienta de generación de código:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

En `moon.pkg`, importe el entorno de ejecución (`#icode.*` pertenece al espacio de nombres de atributos de herramientas externas de MoonBit, sin advertencias del compilador):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Agregue la marca `#icode._` a una estructura o enumeración, ejecute `icode-gen` para generar el código de codificación/decodificación `*.icode.mbt` y llámelo directamente:

```moonbit
// Codificación y decodificación directas
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Reutilice el búfer de salida para reducir las asignaciones de memoria
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Establezca un límite personalizado de longitud de decodificación (para evitar entradas maliciosas o deformadas)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Interfaz principal

- `encode`: serializa un valor que implementa `Encode` en un flujo de bytes determinista con orden little-endian
- `encode_with_out`: serializa reutilizando un búfer `Out`
- `decode`: decodifica un valor que implementa `Decode` utilizando el límite por defecto; en caso de fallo, lanza `IcodeError`
- `decode_with_limit`: decodifica utilizando un límite personalizado de longitud de columna
- `Out::new` / `Out::clear`: crea y restablece un búfer de codificación reutilizable
- `IcodeError`: enumeración de errores de decodificación (incluye desbordamiento, codificación deformada, fallo de validación UTF-8, claves duplicadas, etc.)
