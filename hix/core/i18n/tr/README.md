# hix/core

`hix` sunucu tarafı RPC çekirdek çalışma zamanı; toplu istekleri kod çözmekten, alt çağrıları eşzamanlı olarak zamanlamaktan ve yanıtları tamamlanma sırasına göre akışlı bir şekilde yazmaktan sorumludur.

Yanıt başlığı yazma bariyeri aracılığıyla `Set-Cookie` ile yanıt başlıklarının yazılmasını koordine eder; aynı toplu işlem kapsamındaki kimlik doğrulama, doğrulama kodu gibi asenkron olarak çekilen sonuçları toplu bağlam önbelleği aracılığıyla yeniden kullanır ve istemci bağlantısı kesildiğinde veya zaman aşımı gerçekleştiğinde tamamlanmamış görevleri otomatik olarak iptal eder.

Çevrimiçi iletişim protokolü tanımı için [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) adresine, HTTP hizmet altyapısı için ise [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) adresine bakın.

## Kullanım örneği

`moon.pkg` dosyasında dahil edin:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler`'ı uygulayın ve bir HTTP hizmeti olarak bağlayın:

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // Aynı toplu işlem kapsamındaki çoklu çağrılar aynı çekici sonuçları paylaşır
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head bildirildikten sonra yanıt başlıkları ve çerezler güvenli bir şekilde yazılabilir
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// Yönlendiriciye bağlayın ve toplu işlem parametrelerini yapılandırın
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Arayüz açıklaması

### Hizmet zamanlaması ve yapılandırması

- `RpcHandler`: Sunucu uç noktası dağıtım özelliği; `func_meta(func_id)` ve asenkron `call(ctx, func_id, call_id, arg, tx)` içerir.
- `FuncMeta`: Fonksiyonun statik zamanlama meta verileri; `is_stream`, `writes_head` ve `name` alanlarını içerir, varsayılan değerler `FuncMeta::default()` ile oluşturulabilir.
- `RpcConfig`: Toplu işlem sınırları ve zaman aşımı yapılandırması; `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` ve `head_barrier_timeout_ms` içerir.
- `RpcConfig::max_raw_len()`: Meta veri ek yükü de dahil olmak üzere istek gövdesi bayt üst sınırını hesaplar.
- `RpcService(handler, cfg?)`: `RpcHandler`'ı bir `@srv.Service` olarak sarmalar; `PUT` toplu isteklerini alır ve akışlı bir şekilde yanıt çerçeveleri döndürür.
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: Yanıt başlığı yazma bariyeri için varsayılan bekleme zaman aşımı milisaniyesi.

### Toplu bağlam ve çekiciler

- `Ctx(req, extra_li?, resp_headers?)`: Tek bir HTTP toplu isteği için paylaşılan yürütme bağlamı.
- `Ctx::extract(key, loader)`: Türleştirilmiş `ExtKey[T]` anahtarına göre `loader`'ı aynı toplu işlem kapsamında yalnızca bir kez çalıştırır, sonucu veya hatayı önbelleğe alır.
- `ExtKey()`: Global olarak benzersiz bir toplu çekici tür anahtarı tahsis eder.
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Alt katmandaki istek başlıklarını, alan adını, çözümlenmiş istemci IP'sini, istek özniteliklerini ve ortam değişkenlerini okur.
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Tür baytına göre toplu genişletme yükünü veya doğrulama kodu yanıtını okur.
- `Ctx::resp_headers()`: Yazma bariyeri serbest bırakıldıktan sonra gönderilecek yanıt başlıkları koleksiyonunu alır.
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` veya karşı taraf adres çözümlemesiyle elde edilen istemci IP'sini çeker; `to_string()` ile dizeye dönüştürülebilir.
- `SetHeader(ctx)`: Yanıt başlıklarına yazmak için `set(name, value)` ve `append(name, value)` sağlar.
- `SetCookie(ctx)`: `Set-Cookie` yazmak için `set(attr)`, `set_max(name, value, domain?)` ve `del(name, domain?)` sağlar.

### Yanıt çerçeveleri ve akışlı gönderim

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Başarılı durum çerçevesi ve `icode` kodlu dönüş değeri gönderir.
- `FrameTx::send_err(err)`: İşletme hatası çerçevesi ve `icode` kodlu hata değeri gönderir.
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Belirtilen protokol durum çerçevesini gönderir ve yazma bariyerini otomatik olarak serbest bırakır.
- `FrameTx::release_head()` / `FrameTx::is_closed()`: Yazma bariyerini manuel olarak serbest bırakır veya istemci bağlantısının kesilip kesilmediğini kontrol eder.
- `StreamTx(tx)`: `FrameTx`'i sarmalayan sunucu tarafı akışlı gönderici; `send(item)`, `send_raw(payload)` ve `is_closed()` sağlar.
- `StatusError`: Çekici veya yardımcı mantık tarafından fırlatılan durum istisnası; `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` ve `message()` içerir.
