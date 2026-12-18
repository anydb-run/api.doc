# icode/lib

MoonBit sütunvari ikili serializasiya və deserializasiya əsas kitabxanasıdır, Native (LLVM) və Wasm-GC ikili hədəf üçün nəzərdə tutulub.

Eyni növ sahələr sütunlar üzrə yenidən qruplaşdırılaraq sıxılır; kiçik həcm və yüksək məhsuldarlığa diqqət yetirilir, həmçinin Rust versiyasındakı `icode` ilə little-endian xətt protokoluna uyğunluq qorunur.

## Performans qiymətləndirməsi

${ ./bench.md }

## Quraşdırma və istifadə nümunələri

Asılılıqları və kod generasiya alətini quraşdırın:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

`moon.pkg` faylında iş vaxtı modullarını idxal edin (`#icode.*` MoonBit-in xarici alət atributları ad fəzasına aiddir, kompilyator xəbərdarlığı yoxdur):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Struktura və ya enum-a `#icode._` işarəsi əlavə edin, `icode-gen`-i işə salaraq `*.icode.mbt` kodlaşdırma/deşifr kodunu yaradın, sonra birbaşa çağırın:

```moonbit
// Birbaşa kodlaşdırma və açma
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Yaddaş ayrılmasını azaltmaq üçün çıxış buferindən yenidən istifadə
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Xüsusi açma uzunluğu limiti (zərərli qeyri-standart girişdən qorunma)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Əsas interfeyslər

- `encode`: `Encode` interfeysini həyata keçirən dəyəri deterministik little-endian bayt axınına serializasiya edir
- `encode_with_out`: Serializasiya üçün `Out` buferindən yenidən istifadə edir
- `decode`: Varsayılan limtdən istifadə edərək `Decode` interfeysini həyata keçirən dəyəri açır; uğursuzluq halında `IcodeError` atılır
- `decode_with_limit`: Xüsusi sütun uzunluğu limitindən istifadə edərək açır
- `Out::new` / `Out::clear`: Yenidən istifadə oluna bilən kodlaşdırma buferini yaradır və sıfırlayır
- `IcodeError`: Açma səhvləri enum-u (həddi aşma, qeyri-düzgün kodlaşdırma, UTF-8 yoxlamasının uğursuzluğu, təkrar açarlar və s. daxil olmaqla)
