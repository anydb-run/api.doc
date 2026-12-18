# icode-gen

`anydb/icode`'nin statik kod oluşturma komut satırı aracı, `moonbitlang/parser` resmi sözdizimini kullanarak `#icode.*` harici niteliklerini ayrıştırır ve sıfır yansımalı kodlama/çözme kodu üretir.

## Kurulum

```bash
moon install anydb/icode/icode-gen
```

Varsayılan olarak `~/.moon/bin/icode-gen` konumuna kurulur.

## Komut satırı kullanımı

Projenin kök dizininde veya belirtilen bir dizinde çalıştırın:

```bash
# Mevcut dizini tarayarak *.icode.mbt dosyalarını oluşturun veya güncelleyin
icode-gen

# Yalnızca belirtilen paketi veya dosyayı tarayın
icode-gen src/model.mbt lib/

# Oluşturulan dosyaların güncel olup olmadığını kontrol edin (CI için uygundur; dosyalar güncel değilse sıfır dışı bir çıkış kodu döndürür)
icode-gen --check
```

## Yapılandırma ve açıklamalar

`#icode.*` kullanan paket dizininde `moon.pkg` yapılandırın (iki aşamalı harici araç nitelikleri doğası gereği sıfır uyarı üretir, herhangi bir derleyici uyarısını bastırmaya gerek yoktur):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen`, paket dizinindeki `moon.pkg` dosyasındaki `@takma_ad` alanını otomatik olarak okur (varsayılan `@icode`'tür; `"anydb/icode/lib"` doğrudan içe aktarılıyorsa ve takma ad yoksa `@lib` kullanılır).

Desteklenen tür ve alan açıklamaları:

- `#icode._`: Hem kodlayıcıyı hem de çözücüyu üretir
- `#icode.encode` / `#icode.decode`: Yalnızca kodlama veya yalnızca çözme mantığı üretir (tek başına veya birlikte belirtilebilir)
- `#icode.default` (yapıya veya sondaki alana eklenir): Eski veriler çözümlenirken eksik sondaki alanların `Default::default()` ile doldurulmasına izin verir
- `#icode.default(expr)` (alana eklenir): Eksik alanlar özel bir varsayılan ifadeyle başlatılır
- `#icode.skip`: Bu alanın serileştirilmesini ve ters serileştirilmesini atlar

## Dizin tarama kuralları

`icode-gen` yalnızca normal `.mbt` kaynak kodlarını işler; `*.icode.mbt`, `*_test.mbt` ve `*_wbtest.mbt` dosyalarını atlar. Tarama sırasında aşağıdaki derleme, bağımlılık ve gizli dizinleri otomatik olarak atlar ve kopuk bağlantı hatalarından kaçınmak için simgesel bağlantıları izlemez:

- `.` ile başlayan tüm dizinler (ör. `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` dizinleri ile `*.dSYM` hata ayıklama sembolü dizinleri
