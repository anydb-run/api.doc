# icode-gen

`anydb/icode` üçün statik kod generasiya edən komanda sətiri aləti, `moonbitlang/parser` rəsmi sintaksisinə əsasən `#icode.*` xarici atributlarını təhlil edərək sıfır refleksiyalı kodlaşdırma/şifrə açma kodu yaradır。

## Quraşdırma

```bash
moon install anydb/icode/icode-gen
```

Standart olaraq `~/.moon/bin/icode-gen` yoluna quraşdırılır.

## Komanda aləti istifadəsi

Loyihanın kök qovluğunda və ya göstərilmiş qovluqda icra edin:

```bash
# Cari qovluğu skan edib *.icode.mbt fayllarını yaradır və ya yeniləyir
icode-gen

# Yalnız göstərilmiş paketi və ya faylları skan edir
icode-gen src/model.mbt lib/

# Yaradılmış faylların ən son versiya olub-olmadığını yoxlayır (CI üçün uyğundur; köhnədirsə, sıfırdan fərqli çıxış kodu qaytarır)
icode-gen --check
```

## Konfiqurasiya və açıqlamalar

`#icode.*` istifadə olunan paket qovluğunda `moon.pkg` konfiqurasiya edin (iki mərhələli xarici alət atributları təbii olaraq sıfır xəbərdarlıq vermir, heç bir kompilyator xəbərdarlığının bloklanmasına ehtiyac yoxdur):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` paket qovluğundakı `moon.pkg` faylında yerləşən `@alias`ı avtomatik oxuyacaq (standart `@icode`-dir; `"anydb/icode/lib"` birbaşa idxal edilərsə və alias göstərilməsə, `@lib` istifadə olunur).

Dəstəklənən tiplər və sahə açıqlamaları:

- `#icode._`: kodlaşdırıcı və şifrə açma alətini eyni zamanda yaradır
- `#icode.encode` / `#icode.decode`: yalnız kodlaşdırma və ya yalnız şifrə açma məntiqini yaradır (ayrı-ayrı və ya birlikdə işarələnə bilər)
- `#icode.default` (strukturda və ya son sahədə işarələnir): köhnə məlumatların şifrə açılması zamanı çatışmayan son sahələrin `Default::default()` əsasında doldurulmasına imkan verir
- `#icode.default(expr)` (sahədə işarələnir): çatışmayan sahə xüsusi standart ifadə ilə ilkinləşdirilir
- `#icode.skip`: həmin sahənin serializasiyası və deserializasiyası atlanılır

## Qovluq skan qaydaları

`icode-gen` yalnız adi `.mbt` mənbə kodlarını emal edir; `*.icode.mbt`, `*_test.mbt` və `*_wbtest.mbt` fayllarını keçir. Skan zamanı aşağıdakı quruluş, asılılıq və gizli qovluqları avtomatik keçir, həmçinin qopmuş simvolik keçidlərdən yaranan xətalardan çəkinmək üçün simvolik keçidlərə daxil olmur:

- `.` ilə başlayan bütün qovluqlar (məsələn, `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` və `*.dSYM` sınaq-simbol qovluqları
