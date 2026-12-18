# anydb/icode

Native (LLVM) va Wasm-GC ikki maqsadiga qaratilgan MoonBit ustunli ikkilik serializatsiya va deserializatsiya kutubxonasi; Rust versiyasidagi `icode` va JS versiyasidagi `@i18n.site/icode` bilan little-endian chiziq protokoli bo'yicha baytma-bayt o'zaro moslikni saqlaydi.

Bir xil turdagi maydonlar ustun bo'yicha qayta tashkil etiladi; bitli siqish, PFOR istisno tuzatish, satr bo'limli lug'at va v128 SIMD / skalyar kanallar yordamida yuqori unumdorlik va kichik kodlash hajmi bir vaqtda ta'minlanadi.

## O'rnatish va sozlash

Loyihaga ish vaqti bog'liqliklarini qo'shing va kod yaratish komandalar qatori dasturini o'rnatish:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Kodlash va dekodlash talab etiladigan paket katalogida `moon.pkg` ni sozlang (MoonBit tashqi vosita atributlari nomlar fazosidagi `#icode.*` dan foydalaniladi, kompilyator nol ogohlantirish beradi, hech qanday ogohlantirishni o‘chirish talab etilmaydi):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Tezkor boshlash

Strukturaga yoki enumeratsiyaga `#icode._` belgisini qo‘ying (yoki alohida `#icode.encode` / `#icode.decode` belgisini qo‘llang):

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

`icode-gen` ni ishga tushirib, shu katalogda `*.icode.mbt` kodlash va kodni ochish kodini yarating (CI tekshiruv rejimida `icode-gen --check` dan foydalaning):

```bash
icode-gen
icode-gen --check
```

Ish kodi to'g'ridan-to'g'ri serializatsiya yoki deserializatsiya bajaring:

```moonbit
// To'g'ridan-to'g'ri kodlash va kodni ochish
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Xotira ajratishni kamaytirish uchun chiqish buferidan qayta foydalanish
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Kodni ochish uzunligining maxsus yuqori chegarasi (zararli buzilgan kirishlarga qarshi)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modul tarkibi

- `anydb/icode/lib`: asosiy ustunli ikkilik ish vaqti moduli (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD va skalyar siqish deserializatorlari)
- `anydb/icode/ast`: `moonbitlang/parser` asosidagi `#icode.*` sintaksisini tahlil qilish va kod yaratgich kutubxonasi
- `anydb/icode/icode-gen`: mustaqil bajariladigan `icode-gen` kod yaratish vositasi; manba kodini skanerlab, `*.icode.mbt` fayllarini yaratadi

## Unumdorlik baholashi

`log`, `mesh`, `minecraft_savedata` va `mk48` to'rtta mezon asosida, Native (Apple M2 Max) hamda Wasm-GC (moonrun release) muhitlarida rasmiy `moonbitlang/protobuf` va `@json` bilan taqqoslash:

- `moonbitlang/protobuf` bilan taqqoslaganda: ikki maqsadli serializatsiyaning geometrik o‘rtacha unumdorligi 16,5x oshgan (Native 31,0x, Wasm-GC 8,8x), deserializatsiya 10,8x oshgan (Native 8,9x, Wasm-GC 13,0x), dastlabki hajm 57,5% ga kamaygan
- `core/json` bilan taqqoslaganda: ikki maqsadli serializatsiyaning geometrik o‘rtacha unumdorligi 23,6x oshgan (Native 33,1x, Wasm-GC 16,8x), deserializatsiya 28,8x oshgan (Native 26,7x, Wasm-GC 31,1x), dastlabki hajm 87,6% ga kamaygan

![MoonBit serializatsiya va deserializatsiya unumdorligi taqqoslamasi (Native va Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit kodlash hajmi taqqoslamasi (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
