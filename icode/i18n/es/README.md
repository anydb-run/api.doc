# anydb/icode

Biblioteca de serialización y deserialización binaria columnar de MoonBit orientada a los objetivos nativo (LLVM) y Wasm-GC, interoperable byte a byte mediante un protocolo de línea little-endian con la versión en Rust de `icode` y la versión en JS de `@i18n.site/icode`.

Reorganiza los campos del mismo tipo por columnas y combina compresión a nivel de bit, corrección de excepciones PFOR, diccionario segmentado de cadenas y canales SIMD v128 / escalares para equilibrar un alto caudal con un tamaño de codificación reducido.

## Instalación y configuración

Añade las dependencias de tiempo de ejecución al proyecto e instala la herramienta de línea de comandos para la generación de código:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

En el directorio del paquete que requiera codificación y decodificación, configure `moon.pkg` (utilizando el espacio de nombres de atributos de herramientas externas de MoonBit `#icode.*`; el compilador emite cero advertencias y no es necesario desactivar ninguna):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Inicio rápido

Anote la estructura o enumeración con `#icode._` (o anote por separado `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Ejecuta `icode-gen` para generar el código de codificación y decodificación `*.icode.mbt` en el mismo directorio (en el modo de verificación de CI, utiliza `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Serializa o deserializa directamente en el código de negocio:

```moonbit
// Codificación y decodificación directas
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Reutiliza el búfer de salida para reducir las asignaciones de memoria
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Establece un límite personalizado para la longitud de decodificación (para protegerse contra entradas maliciosas y deformadas)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Composición de los módulos

- `anydb/icode/lib`: entorno de ejecución binario columnar principal (`Encode`, `Decode`, `Out`, `IcodeError` y decodificadores de compresión SIMD y escalar)
- `anydb/icode/ast`: biblioteca de análisis de la sintaxis `#icode.*` y generación de código basada en `moonbitlang/parser`
- `anydb/icode/icode-gen`: herramienta ejecutable independiente `icode-gen` que escanea el código fuente y genera archivos `*.icode.mbt`

## Evaluación del rendimiento

Basada en cuatro conjuntos de referencia —`log`, `mesh`, `minecraft_savedata` y `mk48`—, se compara con `moonbitlang/protobuf` y `@json` oficiales en entornos nativo (Apple M2 Max) y Wasm-GC (moonrun release):

- En comparación con `moonbitlang/protobuf`: el rendimiento medio geométrico de la serialización en ambos objetivos mejora 16,5 veces (31,0 en Native y 8,8 en Wasm-GC), la deserialización mejora 10,8 veces (8,9 en Native y 13,0 en Wasm-GC), y el tamaño original se reduce un 57,5 %
- En comparación con `core/json`: el rendimiento medio geométrico de la serialización en ambos objetivos mejora 23,6 veces (33,1 en Native y 16,8 en Wasm-GC), la deserialización mejora 28,8 veces (26,7 en Native y 31,1 en Wasm-GC), y el tamaño original se reduce un 87,6 %

![Comparación del rendimiento de serialización y deserialización de MoonBit (Native y Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparación del tamaño de codificación de MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
