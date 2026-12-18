# hix/wire

`hix` RPC ikili hat protokolü tanımı ve sıfır kopyalamalı çerçeve kodlama/kod çözme kütüphanesi.

İstemci tarafındaki toplu istek `CallLi` (`icode` kodlaması) ile sunucu tarafındaki akışlı yanıt çerçevesi `Frame` için hat formatını tanımlar; işaretsiz değişken uzunluklu LEB128 tamsayı kodlama/kod çözme, durum numaralandırma eşlemesi ve toplu işlem sınırları doğrulaması dahildir.

Çalışma zamanı zamanlama uygulaması için [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) dizinine bakın.

## Kullanım örneği

`moon.pkg` içinde dahil edin:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Toplu istek doğrulaması oluşturun ve yanıt çerçevelerini kodlayın/kod çözün:

```moonbit
// Genişletilmiş veriler içeren toplu çağrı oluşturun ve sınırları doğrulayın
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// Kodlayın ve yanıt çerçevelerini akışlı olarak dolaşın
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Arayüz açıklaması

### Toplu istekler ve genişletmeler

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Tek bir HTTP isteğiyle taşınan toplu çağrı tanımıdır; `icode_encode()`, `icode_decode(bytes, limit?)` ve `check(batch_limit?, max_arg_len?, max_body_len?)` parametrelerinin geçerlilik doğrulamasını destekler
- `CallExtra(ExtraKind, Bytes)`: Tüm toplu isteğe eklenen genişletilmiş yüktür; `kind` ve `data` alanlarını içerir
- `ExtraKind`: Genişletme türü numaralandırmasıdır; şu anda `CaptchaAnswer` ve `to_byte()` dönüştürme yöntemini sunar
- `EXTRA_CAPTCHA_ANSWER`: Doğrulama kodu cevabı genişletme türü bayt sabitidir
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Varsayılan tek toplu çağrı sınırı, tek parametre uzunluğu sınırı ve toplam istek gövdesi sınırıdır

### Yanıt çerçeveleri ve durum makinesi

- `Frame(call_id, state, payload)`: Tek bir RPC yanıt çerçevesi yapısıdır; formatı `varint(call_id) | state(1B) | varint(len) | payload` şeklindedir
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` olarak kodlar veya doğrudan `@buf.ByteBuf` içine ekler
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Belirtilen ofsetten tek bir çerçeveyi veya sıfır kopyalamalı yük dilimini kod çözer ve bir sonraki çerçevenin ofset konumunu döndürür
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Tüm yanıt çerçevelerini kod çözer veya çerçeve başına geri çağırma ile dolaşır (geri çağırma `false` döndürdüğünde işlem erken sonlanır)
- `State`: Çerçeve durumu numaralandırmasıdır; `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` durumlarını içerir; `to_byte()`, `from_byte(b)` ve `is_terminal()` yöntemlerini sunar
- `FrameError`: Çerçeve kod çözme hata türüdür; `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` hatalarını ve `message()` yöntemini içerir
