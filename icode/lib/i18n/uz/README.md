# icode/lib

MoonBit — Native (LLVM) va Wasm-GC'ning ikkala maqsadiga mo'ljallangan ustunli ikkilik serializatsiya va deserializatsiyaning asosiy kutubxonasi.

Bir xil turdagi maydonlar ustun bo'yicha qayta tartibga solinib siqiladi; bu kichik hajm va yuqori o'tkazish qobiliyatini birgalikda ta'minlaydi, shuningdek, Rust versiyasidagi `icode` bilan little-endian simli protokolga muvofiqligini saqlaydi.

## Ishlash samaradorligini baholash

${ ./bench.md }

## O‘rnatish va foydalanish misollari

Qaramliklar va kod yaratish vositasini o‘rnating:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

`moon.pkg` fayliga ish vaqtini import qiling (`#icode.*` MoonBit tashqi vositalari atributlari nomlar fazosiga mansub bo‘lib, kompilyatorda hech qanday ogohlantirish bermaydi):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Struktura yoki enumeratsiyaga `#icode._` belgisini qo‘shing, `icode-gen` ni ishga tushirib, `*.icode.mbt` kodlash-dekodlash kodini yarating va undan to‘g‘ridan-to‘g‘ri foydalaning:

```moonbit
// Bevosita kodlash va dekodlash
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Xotira ajratishni kamaytirish uchun chiqish buferidan qayta foydalanish
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Zararli buzilgan kirishlarga qarshi dekodlash uzunligining maxsus chegarasi
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Asosiy interfeyslar

- `encode`: `Encode`'ni amalga oshirgan qiymatni deterministik little-endian bayt oqimiga serializatsiya qiladi
- `encode_with_out`: serializatsiya uchun `Out` buferidan qayta foydalanadi
- `decode`: standart chegaradan foydalanib `Decode`'ni amalga oshirgan qiymatni dekodlaydi; muvaffaqiyatsizlikda `IcodeError` tashlaydi
- `decode_with_limit`: ustun uzunligining maxsus chegarasidan foydalanib dekodlaydi
- `Out::new` / `Out::clear`: qayta foydalaniladigan kodlash buferini yaratish va qayta o'rnatish
- `IcodeError`: dekodlash xatolari enumeratsiyasi (chegara tashqarisiga chiqish, nosog'lom kodlash, UTF-8 tekshiruvi muvaffaqiyatsizligi, takroriy kalitlar va boshqalar)
