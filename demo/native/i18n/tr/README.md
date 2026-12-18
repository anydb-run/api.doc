# demo/native

Örnek uygulamanın yerel HTTP arka uç giriş noktası; ikili RPC arayüzü yönlendirmesi, doğrulama kodu uç noktaları ve yerel süreç işletim parametreleri desteği sunar (statik dosya barındırılmaz).

Hizmet başlatıldığında [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) üzerinden keşif kancalarını kaydeder; böylece yerel ortamda [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) ile tutarlı PostgreSQL ve Valkey hata devretme keşif mantığını çalıştırır.

Ön yüz entegrasyon testi (ör. `Captcha.hix`) için `~/rs/any/webc` dizininde `bun dev` çalıştırın ve varsayılan olarak `18762` portunu dinleyen bu arka uç hizmetiyle birlikte kullanın.

## Yapılandırma seçenekleri

Dinleme adresini ve arka uç bağlantı hedefini ortam değişkenleriyle kontrol edin:

- `HOST` ve `PORT`: Dinleme ana makinesi ve portu; varsayılan olarak `127.0.0.1` ve `18762`

- `PG_URL` ve `VK_URL`: İsteğe bağlı PostgreSQL/Valkey bağlantı dizgileri; virgülle ayrılmış birden çok eş düğüm adresini destekler

- `REUSE_PORT` ve `PIN_CPU`: Port yeniden kullanma anahtarı ve CPU çekirdek sabitleme numarası

- `CTRL_UDS` ve `READY_FILE`: Kontrol soket yolu ve hazır port bildirim dosyası; test betiklerinin hizmetin başlamasını senkronize biçimde beklemesini sağlar

## Derleme ve test

```sh
# Yerel arka ucu derleyin ve başlatın (varsayılan olarak http://127.0.0.1:18762 adresini dinler)
moon run --target native demo/native

# demo/native ve demo/cf kapsamındaki uçtan uca testleri çalıştır
bun test ./demo/test.js
```
