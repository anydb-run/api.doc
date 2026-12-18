# icode/lib

Prif lyfrgell dilyniant a datgodi binaraidd colofnol MoonBit, wedi'i anelu at ddau darged: Native (LLVM) a Wasm-GC.

Aildrefnir a chymysgwir meysydd o'r un math yn ôl colofnau, gan gydbwyso maint bach â throthyn uchel, gan gadw at yr un protocol trefn fechan â fersiwn Rust o `icode`.

## Gwerthusiad perfformiad

${ ./bench.md }

## Enghraifft o osod a defnyddio

Osod y dibyniaethau a'r offeryn cynhyrchu cod:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Yn `moon.pkg`, mewnforiwch yr amser rhedeg (mae `#icode.*` yn perthyn i ofod enwau nodweddion offeryn allanol MoonBit, dim rybuddion gan y compilydd):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Ychwanegwch y nod `#icode._` ar strwythur neu enghraifft, rhedeg `icode-gen` i gynhyrchu'r cod codi/dadgodi `*.icode.mbt`, ac yna galw'n uniongyrchol:

```moonbit
// Codiwch a datgodiwch yn uniongyrchol
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Ail-ddefnyddiwch y byffer allbwn i leihau neilltuo cof
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Diffinio terfyn hyder datgodiwch addasiedig (i atal mewnbwn anffurffedig mhalurol)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Rhyngwynebau craidd

- `encode`: Dilynu gwerth sy'n gweithredu `Encode` i lif baidau trefn fechan bendant
- `encode_with_out`: Ail-ddefnyddio'r byffer `Out` ar gyfer dilyniant
- `decode`: Datgodi gwerth sy'n gweithredu `Decode` gan ddefnyddio'r terfyn ddiofyn; os oes gwall, taflir `IcodeError`
- `decode_with_limit`: Datgodi gan ddefnyddio terfyn hyder colofn addasiedig
- `Out::new` / `Out::clear`: Creu ac ailosod byffer codio y gellir ei ail-ddefnyddio
- `IcodeError`: Enu gwallau datgodi (gan gynnwys all o gam, codiad anffurffedig, methiant gwirio UTF-8, allwedd ailadrodd, ac ati)
