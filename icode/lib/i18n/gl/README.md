# icode/lib

MoonBit é a biblioteca central de serialización e deserialización binaria columnar, orientada aos dous obxectivos Native (LLVM) e Wasm-GC.

Os campos do mesmo tipo reorganízanse e comprímense por columnas, combinando un tamaño reducido cunha elevada capacidade de procesamento, e mantéñese a compatibilidade do protocolo de rede en orde little-endian coa versión de Rust de `icode`.

## Avaliación do rendemento

${ ./bench.md }

## Exemplos de instalación e uso

Instalar as dependencias e a ferramenta de xeración de código:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importar o tempo de execución en `moon.pkg` (`#icode.*` pertence ao espazo de nomes de propiedades de ferramentas externas de MoonBit, sen avisos do compilador):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Engadir a marca `#icode._` a unha estrutura ou enumeración, executar `icode-gen` para xerar o código de codificación/decodificación `*.icode.mbt` e chamalo directamente:

```moonbit
// Codificación e decodificación directas
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Reutilizar o búfer de saída para reducir as asignacións de memoria
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Definir un límite personalizado de lonxitude para a decodificación (contra entradas maliciosas mal formadas)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Interfaces principais

- `encode`: serializa un valor que implementa `Encode` nun fluxo de bytes determinista en orde little-endian
- `encode_with_out`: serializa reutilizando o búfer `Out`
- `decode`: decodifica un valor que implementa `Decode` empregando o límite predeterminado; en caso de fallo, lánzase `IcodeError`
- `decode_with_limit`: decodifica empregando un límite personalizado de lonxitude das columnas
- `Out::new` / `Out::clear`: crea e reinicia un búfer de codificación reutilizable
- `IcodeError`: enumeración de erros de decodificación (inclúe desbordamento de intervalo, codificación mal formada, fallo de validación de UTF-8, claves duplicadas, etc.)
