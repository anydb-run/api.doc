# icode/lib

MoonBit kolonveida binārās serializācijas un deserializācijas pamatbibliotēka, kas paredzēta diviem mērķu vidiem — Native (LLVM) un Wasm-GC.

Viena tipa lauki tiek pārkārtoti un saspiesti kolonnās, apvienojot nelielu izmēru ar augstu caurlaidespēju, saglabājot saderību ar Rust versijas `icode` mazā gala secības protokolu.

## Veiktspējas novērtējums

${ ./bench.md }

## Instalēšanas un lietošanas piemērs

Instalējiet atkarības un koda ģenerēšanas rīkus:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Failā `moon.pkg` importējiet izpildlaiku (`#icode.*` pieder MoonBit ārējo rīku atribūtu nosaukumu telpai – bez kompilatora brīdinājumiem):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Pievienojiet `#icode._` atzīmi struktūrai vai enumerācijai, palaidiet `icode-gen`, lai ģenerētu `*.icode.mbt` kodēšanas un dekodēšanas kodu, un pēc tam to tieši izsauciet:

```moonbit
// Tieša kodēšana un atkodēšana
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Atkārtota izvades bufera izmantošana atmiņas piesaistes samazināšanai
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Pielāgots maksimālais atkodēšanas garums (aizsardzība pret ļaunprātīgi deformētiem ievadiem)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Pamata saskarne

- `encode`: serializē vērtību, kas īsteno `Encode`, deterministiskā mazā gala secības baitu plūsmā
- `encode_with_out`: serializē, atkārtoti izmantojot `Out` buferi
- `decode`: atkodē vērtību, kas īsteno `Decode`, izmantojot noklusējuma ierobežojumu; kļūdas gadījumā izmet `IcodeError`
- `decode_with_limit`: atkodē, izmantojot pielāgotu kolonnu garuma ierobežojumu
- `Out::new` / `Out::clear`: izveido un atiestata atkārtoti izmantojamu kodēšanas buferi
- `IcodeError`: atkodēšanas kļūdu enumerācija (ieskaitot robežas pārsniegšanu, deformētu kodējumu, UTF-8 validācijas kļūdu, dubultus atslēgvārdus u. c.)
