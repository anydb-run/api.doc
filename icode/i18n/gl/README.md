# anydb/icode

Biblioteca de serialización e deserialización binaria columnar de MoonBit, orientada aos dous obxectivos Native (LLVM) e Wasm-GC, mantendo interoperabilidade byte a byte da liña de protocolo en orde little-endian coa versión en Rust de `icode` e coa versión en JS de `@i18n.site/icode`.

Os campos do mesmo tipo reagrúpanse por columnas, combinados con compresión a nivel de bit, corrección de excepcións PFOR, dicionario segmentado de cadeas e canles v128 SIMD / escalares, equilibrando alto rendemento cun volume de codificación reducido.

## Instalación e configuración

Engade as dependencias de tempo de execución ao proxecto e instala a ferramenta de liña de comandos para xerar código:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Configura `moon.pkg` no directorio do paquete que require codificación/descodificación (emprega o espazo de nomes de atributos de ferramentas externas de MoonBit `#icode.*`, cero avisos do compilador, sen necesidade de desactivar ningunha alerta)：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Inicio rápido

Anota `#icode._` nos structs ou enums (ou anota individualmente `#icode.encode` / `#icode.decode`)：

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

Executa `icode-gen` para xerar no mesmo directorio o código de codificación e decodificación `*.icode.mbt` (no modo de verificación de CI, usa `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Serializa ou deserializa directamente no código de negocio:

```moonbit
// Codificación e decodificación directas
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Reutiliza o búfer de saída para reducir as asignacións de memoria
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Limite personalizado da lonxitude de decodificación (para protexer contra entradas maliciosas e defectuosas)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Composición dos módulos

- `anydb/icode/lib`: tempo de execución binario columnar principal (`Encode`, `Decode`, `Out`, `IcodeError`, descodificadores de compresión SIMD e escalar)
- `anydb/icode/ast`: biblioteca de análise da sintaxe `#icode.*` e xeración de código baseada en `moonbitlang/parser`
- `anydb/icode/icode-gen`: ferramenta de xeración de código independente e executable `icode-gen` que examina o código fonte e xera `*.icode.mbt`

## Avaliación do rendemento

A partir de catro conxuntos de referencia —`log`, `mesh`, `minecraft_savedata` e `mk48`—, compárase `moonbitlang/protobuf` oficial e `@json` en Native (Apple M2 Max) e Wasm-GC (moonrun release):

- En comparación con `moonbitlang/protobuf`: o rendemento medio xeométrico de serialización nos dous obxectivos aumenta un 16.5x (Native 31.0x, Wasm-GC 8.8x), a deserialización aumenta un 10.8x (Native 8.9x, Wasm-GC 13.0x) e o tamaño orixinal redúcese un 57.5%
- En comparación con `core/json`: o rendemento medio xeométrico de serialización nos dous obxectivos aumenta un 23.6x (Native 33.1x, Wasm-GC 16.8x), a deserialización aumenta un 28.8x (Native 26.7x, Wasm-GC 31.1x) e o tamaño orixinal redúcese un 87.6%

![Comparación do rendemento de serialización e deserialización de MoonBit (Native e Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparación do volume de codificación de MoonBit (icode, moonbitlang/protobuf e JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
