# hix/wire

`hix` RPC ikili xətt protokolunun tərifləri və sıfır köçürməli çərçivə kodlaşdırma/şifrədən çıxarma kitabxanası.

Müştərinin toplu sorğusu `CallLi` (`icode` kodlaşdırması) və serverin axınla cavab çərçivəsi `Frame` üçün xətt formatını müəyyən edir; daxili işarəsiz dəyişən uzunluqlu tam ədəd LEB128 kodlaşdırma/şifrədən çıxarma, vəziyyət enum xəritələməsi və toplu emal sərhəd yoxlanmaları daxildir.

İş vaxtı planlaşdırma reallaşdırması [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) bölməsində göstərilir.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Toplu sorğu yoxlanmasını qurun və cavab çərçivələrini kodlaşdırın/şifrədən çıxarın:

```moonbit
// Əlavə məlumatları ehtiva edən toplu çağırışı qurun və sərhədləri yoxlayın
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

// Kodlaşdırın və cavab çərçivələrini axınla gəzin
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Arayüz izahı

### Toplu sorğular və əlavələr

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Tək HTTP sorğusu ilə göndərilən toplu çağırış təsviri; `icode_encode()`, `icode_decode(bytes, limit?)` və `check(batch_limit?, max_arg_len?, max_body_len?)` vasitəsilə parametrlərin qanuniliyinin yoxlanılmasını dəstəkləyir
- `CallExtra(ExtraKind, Bytes)`: Bütün toplu sorğuya əlavə olunan əlavə yük; sahələri `kind` və `data`
- `ExtraKind`: Əlavə növləri enumu; hazırda `CaptchaAnswer` və `to_byte()` çevirmə metodunu təqdim edir
- `EXTRA_CAPTCHA_ANSWER`: Doğrulama kodu cavabı əlavə növünün bayt sabiti
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Bir toplu çağırışın defolt limitləri, bir parametrin uzunluq limiti və ümumi sorğu gövdəsinin uzunluq limiti

### Cavab çərçivələri və vəziyyət maşını

- `Frame(call_id, state, payload)`: Tək RPC cavab çərçivəsi strukturu; formatı `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` növünə kodlaşdırır və ya birbaşa `@buf.ByteBuf`-a əlavə edir
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Göstərilən ofsetdən tək çərçivəni şifrədən çıxarır və ya sıfır köçürmə ilə yük dilimini çıxarır; növbəti çərçivənin ofsetini qaytarır
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Bütün cavab çərçivələrini şifrədən çıxarır və ya çərçivə üzrə geri çağırma ilə gəzir (geri çağırma `false` qaytararsa, proses erkən dayandırılır)
- `State`: Çərçivə vəziyyətləri enumu; `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` vəziyyətlərini ehtiva edir; `to_byte()`, `from_byte(b)` və `is_terminal()` metodlarını təqdim edir
- `FrameError`: Çərçivə şifrədən çıxarma səhvləri növü; `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` səhvlərini ehtiva edir və `message()` metoduna malikdir
