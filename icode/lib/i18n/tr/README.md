# icode/lib

MoonBit'in Native (LLVM) ve Wasm-GC hedeflerine yönelik sütun tabanlı ikili serileştirme ve ters serileştirme çekirdek kütüphanesi

Benzer türdeki alanlar sütunlar halinde yeniden düzenlenip sıkıştırılarak hem küçük boyut hem de yüksek iş hacmi sağlanır; Rust sürümündeki `icode` ile little-endian hat protokolü uyumluluğu korunur

## Performans Değerlendirmesi

${ ./bench.md }

## Kurulum ve kullanım örnekleri

Bağımlılıkları ve kod oluşturma aracını kurun:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

`moon.pkg` dosyasında çalışma zamanını içe aktarın (`#icode.*` MoonBit'in harici araç öznitelik ad alanına aittir, derleyici uyarısı vermez):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Struct veya enum üzerine `#icode._` işareti ekleyin, `icode-gen` aracını çalıştırarak `*.icode.mbt` kodlama/çözme kodunu oluşturun ve ardından doğrudan çağırın:

```moonbit
// Doğrudan kodlama ve çözme
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Bellek tahsisini azaltmak için çıktı tamponunu yeniden kullanma
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Kötü niyetli bozuk girdilere karşı özel çözme uzunluk sınırı belirleme
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Temel Arayüzler

- `encode`: `Encode` arayüzünü uygulayan bir değeri deterministik little-endian bayt akışına serileştirir
- `encode_with_out`: Serileştirme için `Out` tamponunu yeniden kullanır
- `decode`: Varsayılan sınır ile `Decode` arayüzünü uygulayan bir değeri çözer; başarısızlıkta `IcodeError` fırlatır
- `decode_with_limit`: Özel sütun uzunluk sınırı ile çözme yapar
- `Out::new` / `Out::clear`: Yeniden kullanılabilir kodlama tamponu oluşturur ve sıfırlar
- `IcodeError`: Çözme hatalarını temsil eden enum (sınır aşımı, bozuk kodlama, UTF-8 doğrulama hatası, tekrarlanan anahtar vb.)
