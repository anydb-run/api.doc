# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) tabanlı, Cloudflare Workers Wasm-GC üzerinde biner RPC ve doğrulama kodu arayüzlerini çalıştıran backend örneği; `cloudflare:sockets` üzerinden PostgreSQL ve Valkey düğümlerini keşfeder (statik dosya barındırılmaz).

Dinamik istekler, JSPI dışı geri çağrı köprüsü aracılığıyla MoonBit coroutinelarına aktarılır; böylece yerel giriş noktasıyla tutarlı iş akışı yönlendirmesi ve çoklu düğüm arıza geçişi sağlanır.

Ön uç entegrasyon testi (örn. `Captcha.hix`) için `~/rs/any/webc` dizininde `bun dev` çalıştırın; bu, varsayılan olarak `18762` portunu dinleyen `bun demo/cf/dev.js` ile birlikte kullanılır.

## Mimarî ve Yeniden Kullanılabilirlik

- Hedefler arası sonda uyumluluk kütüphanesi [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` ve `VK_URL` ayrıştırma ile çoklu düğüm tespit mantığını kapsar; bu örnek ve [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) tarafından ortak çağrılır
- Giriş yapıştırıcısı [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): Modül başlatıldığında `@cf_sock.init_cf_sockets()`, `@demo_db.register()` ve yönlendirme fabrikasını kaydeder; ana programa `cf_on` ve `http_start` işlevlerini dışa aktarır
- Soket köprüsü giriş noktası [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): Saf HTTP köprüsünün üzerine `cloudflare:sockets` eklenir; istekler [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) tarafından doğrudan köprü katmanına yönlendirilir.
- Ortak betikler ve test yardımcıları: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) ikili çerçeve kodlama/kod çözme ve işlev tanımlayıcı ayrıştırma işlemlerinden sorumludur; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` çalışma dizinini oluşturur; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) yerel simülasyon hizmeti sunar

## Performans ve Boyut Optimizasyonu

- Satır içi SIMD128 komutları: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` ve `wasm-gc` hedefleri için [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) modülünü etkinleştirir; `@simd` vektör komutları ile arabellek bayt erişimini hızlandırır
- Birleşik optimizasyon ön ayarları: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ve [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js), Cloudflare Workers tarafından desteklenen özellik setini yönetir; [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ve [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) ile varsayılan olarak etkinleştirilir
- Yayınlama kesme ve hata ayıklama dengesi: Release derlemeleri `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ve `--strip-*` ile hata ayıklama bölümlerini temizler; Debug derlemeleri `-O1 -g` ile hata ayıklama sembollerini korur. Betikler `--opt` ile optimizasyon seviyesini geçersiz kılmayı destekler
- Bâğlama aşaması dize optimizasyonu: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` ve `imported-string-constants` seçeneklerini etkinleştirir; `wasm_esm_integration_builtins`

## Yapılandırma Açıklaması

- Hedef Worker adı: Yerel `demo/cf/conf/cf/CF.js` dosyasından `CF_NAME` dışa aktarın veya `CF_WORKER_NAME` ortam değişkeniyle üzerine yazın; yapılandırılmamışsa [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) dosyasına geri dönülür
- Arayüz kimlik bilgileri: `~/.config/token/cf.js` dosyasından `CF_TOKEN` ve `CF_ID` dışa aktarın
- Veritabanı ve önbellek algılama: `demo/cf/conf/cf/env.js` dosyasında veya ortam değişkenlerinde `PG_URL`, `VK_URL` ayarlayın; birden fazla eş düğüm için İngilizce virgülle ayırın, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) bunları `secret_text` olarak tanıyıp yükler ve bağlar

```sh
# Çok düğümlü bağlantı dizesi örneği
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Çalıştırma ve dağıtım

```sh
# demo/native ve demo/cf'u kapsayan uçtan uca testleri çalıştırır (SIMD128, RPC, doğrulama kodu ve arıza geçişini doğrular)
bun test ./demo/test.js

# Yerel workerd geliştirme hizmetini başlatır (varsayılan olarak http://127.0.0.1:18762 dinler)
bun demo/cf/dev.js

# Ürünleri sırasıyla Debug ve Release optimizasyon seviyelerinde derleyin
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Paketleyip optimize edin, Cloudflare Workers'a yükleyip dağıtın ve çevrimiçi doğrulamayı çalıştırın
bun demo/cf/dist.js
```
