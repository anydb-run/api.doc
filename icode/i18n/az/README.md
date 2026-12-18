# anydb/icode

Native (LLVM) və Wasm-GC hədəf platformaları üçün MoonBit sütunlu binar seriallaşdırma və deseriallaşdırma kitabxanası; Rust versiyasındakı `icode` və JS versiyasındakı `@i18n.site/icode` ilə little-endian naqil protokolu üzrə bayt-bayt qarşılıqlı işləyir.

Oxşar sahələr sütunlar üzrə yenidən qruplaşdırılır; bit sıxılması, PFOR istisna düzəlişləri, sətir seqmentləri lüğəti və v128 SIMD / skalyar kanallar vasitəsilə yüksək ötürmə qabiliyyəti ilə kiçik kodlaşdırılmış həcm arasında balans yaradılır.

## Quraşdırma və konfiqurasiya

Layihəyə iş vaxtı asılılığını əlavə edin və kod generasiyası üçün əmr sətri alətini quraşdırın:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Kodlaşdırma və kodu açma tələb olunan paket kataloqunda `moon.pkg` faylını konfiqurasiya edin (MoonBit-in xarici alət atributları ad idəliyi `#icode.*` istifadə olunur; kompilyator heç bir xəbərdarlıq vermir, heç bir xəbərdarlığın söndürülməsinə ehtiyac yoxdur):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Sürətli başlanğıc

Struktur və ya enum üzərində `#icode._` qeydini işlədin (və ya ayrıca `#icode.encode` / `#icode.decode` qeydlərini işlədin):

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

Eyni kataloqda `*.icode.mbt` kodlaşdırma və dekodlaşdırma kodu yaratmaq üçün `icode-gen` əmrini işə salın (CI yoxlama rejimində `icode-gen --check` istifadə edin):

```bash
icode-gen
icode-gen --check
```

Biznes kodunda birbaşa seriallaşdırma və ya deseriallaşdırma həyata keçirin:

```moonbit
// Birbaşa kodlaşdırma və dekodlaşdırma
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Yaddaş ayrılmasını azaltmaq üçün çıxış buferindən təkrar istifadə edin
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Xüsusi dekodlaşdırma uzunluğu həddi (zərərli qüsurlu girişlərdən qorunmaq üçün)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Modulların tərkibi

- `anydb/icode/lib`: əsas sütunlu binar icra mühiti (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD və skalyar sıxılma dekoderləri)
- `anydb/icode/ast`: `moonbitlang/parser` əsasında yaradılmış `#icode.*` sintaksisinin təhlili və kod yaradıcısı kitabxanası
- `anydb/icode/icode-gen`: mənbə kodunu skan edən və `*.icode.mbt` faylları yaradan müstəqil icra oluna bilən `icode-gen` kod generasiyası aləti

## Performansın qiymətləndirilməsi

`log`, `mesh`, `minecraft_savedata` və `mk48` olmaqla dörd benchmark əsasında Native (Apple M2 Max) və Wasm-GC (moonrun release) platformalarında rəsmi `moonbitlang/protobuf` və `@json` ilə müqayisə:

- `moonbitlang/protobuf` ilə müqayisədə: iki hədəf üçün serializasiyanın həndəsi orta məhsuldarlığı 16,5 dəfə artıb (Native 31,0 dəfə, Wasm-GC 8,8 dəfə); deserializasiya 10,8 dəfə artıb (Native 8,9 dəfə, Wasm-GC 13,0 dəfə); ilkin həcm 57,5% azalıb
- `core/json` ilə müqayisədə: iki hədəf üçün serializasiyanın həndəsi orta məhsuldarlığı 23,6 dəfə artıb (Native 33,1 dəfə, Wasm-GC 16,8 dəfə); deserializasiya 28,8 dəfə artıb (Native 26,7 dəfə, Wasm-GC 31,1 dəfə); ilkin həcm 87,6% azalıb

![MoonBit-in serializasiya və deserializasiya məhsuldarlığının müqayisəsi (Native və Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit kodlaşdırılmış həcmin müqayisəsi (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
