# icode/lib

Kluczowa biblioteka kolumnowej serializacji i deserializacji binarnej w MoonBit, obsługująca podwójne cele: Native (LLVM) oraz Wasm-GC.

Pola tego samego typu są grupowane kolumnowo i kompresowane, zapewniając zarówno mały rozmiar, jak i wysoką przepustowość, przy zachowaniu zgodności protokołu binarnego w kolejności little-endian z wersją `icode` w Rust.

## Ocena wydajności

${ ./bench.md }

## Przykłady instalacji i użycia

Instalacja zależności i narzędzi do generowania kodu:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

W pliku `moon.pkg` zaimportuj środowisko uruchomieniowe (`#icode.*` należy do przestrzeni nazw atrybutów zewnętrznych narzędzi MoonBit, zero ostrzeżeń kompilatora):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Na strukturach lub wyliczeniach dodaj znacznik `#icode._`, uruchom `icode-gen`, aby wygenerować kod do kodowania i dekodowania `*.icode.mbt`, a następnie wywołaj go bezpośrednio:

```moonbit
// Bezpośrednie kodowanie i dekodowanie
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Ponowne wykorzystanie bufora wyjściowego w celu redukcji alokacji pamięci
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Niestandardowy limit długości dekodowania (ochrona przed złośliwymi, nieprawidłowymi danymi wejściowymi)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Główne interfejsy

- `encode`: serializuje wartość implementującą `Encode` do deterministycznego strumienia bajtów w kolejności little-endian
- `encode_with_out`: serializuje dane, ponownie wykorzystując bufor `Out`
- `decode`: dekoduje wartość implementującą `Decode` przy użyciu domyślnego limitu; w razie błędu rzuca `IcodeError`
- `decode_with_limit`: dekoduje dane przy użyciu niestandardowego limitu długości kolumny
- `Out::new` / `Out::clear`: tworzy i resetuje bufor kodowania przeznaczony do ponownego wykorzystania
- `IcodeError`: wyliczenie błędów dekodowania (obejmujące przekroczenie zakresu, nieprawidłową strukturę kodowania, niepowodzenie weryfikacji UTF-8, duplikaty kluczy itp.)
