# anydb/icode

Native (LLVM) ve Wasm-GC çift hedefli MoonBit sütun bazlı ikili serileştirme/deserileştirme kütüphanesi; Rust sürümü `icode` ve JS sürümü `@i18n.site/icode` ile küçük uç (little-endian) hat protokolü düzeyinde bayt bayt uyumludur.

Benzer alanlar sütun bazında yeniden düzenlenir; bit sıkıştırma, PFOR aykırı düzeltme, dize segmentli sözlük ve v128 SIMD / skaler kanalları bir arada kullanılarak yüksek veri aktarım hızı ile düşük kodlama hacmi bir arada sağlanır.

## Kurulum ve Yapılandırma

Proje çalışma zamanı bağımlılığını ekleyin ve kod üretici komut satırı aracını yükleyin:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Kodlama ve kod çözme gerektiren paket dizininde `moon.pkg` yapılandırın (MoonBit harici araç öznitelik ad alanı `#icode.*` kullanılır; derleyici sıfır uyarı verir, herhangi bir uyarının kapatılmasına gerek yoktur):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Hızlı Başlangıç

Yapı veya enum üzerinde `#icode._` (veya ayrı ayrı `#icode.encode` / `#icode.decode`) belirtin:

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

`icode-gen` çalıştırarak aynı dizindeki `*.icode.mbt` kodlama/çözme kodunu üretin (CI doğrulama modunda `icode-gen --check` kullanılır):

```bash
icode-gen
icode-gen --check
```

İş kodunda doğrudan serileştirme veya deserileştirme yapın:

```moonbit
// Doğrudan kodlama ve çözümleme
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Çıkış tamponunu yeniden kullanarak bellek atamasını azaltın
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Özel çözümleme uzunluk sınırı (kötü niyetli bozuk girdilere karşı)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modül Yapısı

- `anydb/icode/lib`: Çekirdek sütun bazlı ikili çalışma zamanı (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD ve skaler sıkıştırma çözümleyicileri)
- `anydb/icode/ast`: `moonbitlang/parser` tabanlı `#icode.*` sözdizimi ayrıştırma ve kod oluşturma kütüphanesi
- `anydb/icode/icode-gen`: Bağımsız çalıştırılabilir kod üretme aracı `icode-gen`; kaynak kodu tarar ve `*.icode.mbt` üretir

## Performans Değerlendirmesi

`log`, `mesh`, `minecraft_savedata`, `mk48` olmak üzere dört referans setiyle, Native (Apple M2 Max) ve Wasm-GC (moonrun release) ortamında resmi `moonbitlang/protobuf` ile `@json` karşılaştırması:

- `moonbitlang/protobuf` ile karşılaştırıldığında: çift hedefli serileştirme geometrik ortalama iş hacmi 16,5x artmıştır (Native 31,0x, Wasm-GC 8,8x); ters serileştirme 10,8x artmıştır (Native 8,9x, Wasm-GC 13,0x); ham boyut %57,5 azalmıştır
- `core/json` ile karşılaştırıldığında: çift hedefli serileştirme geometrik ortalama iş hacmi 23,6x artmıştır (Native 33,1x, Wasm-GC 16,8x); ters serileştirme 28,8x artmıştır (Native 26,7x, Wasm-GC 31,1x); ham boyut %87,6 azalmıştır

![MoonBit serileştirme ve ters serileştirme iş hacmi karşılaştırması (Native ve Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit kodlama boyutu karşılaştırması (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
