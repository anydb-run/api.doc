# hix/gen

`hix` RPC kodu oluşturucu; sunucu tarafı API kaynak kodundan otomatik olarak MoonBit yönlendirme dağıtım kodu ve ön uç JS/TS çağrı iskeletleri üretir.

Belirtilen dizindeki MoonBit `pub async fn` arayüzlerini ve `#icode._` veri türlerini tarar, kararlı sayısal fonksiyon kimliklerini otomatik olarak atar ve kalıcı olarak kaydeder (silinmiş fonksiyonlar için yer tutucuları korur); aynı zamanda `icode` kodlayıcı/kod çözücü, sunucu tarafı `RpcHandler` adaptörü ve ön uç tür bildirimleri üretir.

Sunucu tarafı çalışma zamanı için [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) bölümüne, protokol tanımı için [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) bölümüne bakın.

## Çalıştırma Yöntemi

Bu araç yalnızca Native hedefinde derlenip çalıştırılır; tarama dizini ve çıktı yolu komut satırı parametreleriyle belirtilir:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Yaygın komut satırı parametreleri:

- `--api <dir>`: Taranacak API grup kök dizini; varsayılan `api`
- `--gen <dir>`: Oluşturulan MoonBit dağıtım kodunun çıktı dizini; varsayılan `gen`
- `--js <dir>`: Oluşturulan JS ve `.d.ts` istemci kodu dizini; varsayılan `web/ui`
- `--pkg-prefix <mod/path>`: API grup paketinin tam modül ön eki (zorunlu, örn. `anydb/api/demo/app/api`)
- `--write-pkg`: `<gen>/moon.pkg` dosyasını zorla üzerine yazar (varsayılan olarak yalnızca dosya mevcut değilse oluşturulur)
- `-h` / `--help`: Komut satırı kullanım talimatını yazdırır

## Tarama Kuralları ve Ürünler

### Tanımlanan Parametre Rolleri

Oluşturucu, `pub async fn` parametre türlerine göre çalışma zamanı bağlamını otomatik enjekte eder veya çevrimiçi parametreleri kod çözer:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: İstek bağlamı ile yanıt başlığı/Cookie yazma işleyicilerini enjekte eder (`SetCookie` veya `SetHeader` bildirildiğinde otomatik olarak `writes_head: true` olarak işaretlenir)
- `@core.StreamTx[T]`: Fonksiyonu akışlı uç nokta olarak işaretler (`is_stream: true`) ve akışlı göndericiyi sarmalar
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: İsteğe bağlı olarak asenkron çıkarıcıları enjekte eder ve ön uçta ilgili kimlik doğrulama veya doğrulama kodu bağlamalarını oluşturur
- Diğer standart parametreler: Çevrimiçi girdi parametreleri olarak işlenir ve ilgili `icode` kod çözücüleri oluşturulur

### Oluşturulan Dosyaların Açıklaması

- `<api>/<group>/*.icode.mbt`: API kaynak kodunda `#icode._` ile işaretlenmiş türler için kodlayıcı/kod çözücü oluşturur
- `<gen>/func.mbt`: `FUNC_<GROUP>_<FUNC>` sabit eşlemelerini ve `// removed: ...` geçmiş yer tutucu yorumlarını kalıcı olarak kaydeder
- `<gen>/<group>.mbt` ve `<gen>/<group>.icode.mbt`: Her grup için `RpcHandler` uygulamaları, servis oluşturucuları ve çok parametreli kod çözücüler
- `<gen>/mount.mbt` ve `<gen>/moon.pkg`: Tüm `PUT /<group>` yönlendirmelerini tek komutla bağlayan `mount` fonksiyonu ve paket bağımlılık listesi
- `<js>/<Group>.hix/api.js` ve `api.d.ts`: Grup bazında ön uç `icode` kodlama/kod çözme ve çağrı arayüzleri
