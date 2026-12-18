# hix/core

`hix` server tomonidagi RPC asosiy ish vaqti — to‘plamli so‘rovlarni dekodlash, qo‘shimcha chaqiruvlarni parallel rejalashtirish va javob kadrlarini tugallanish tartibida oqim tarzida yozib qaytarishdan javobgar.

Javob boshliqlari uchun yozish to‘sg‘ichi orqali `Set-Cookie` va javob boshliqlarini yozishni muvofiqlashtiradi, to‘plam konteksti keshida bir to‘plam ichidagi identifikator, tekshirish kodi va boshqa asinxron olish natijalarini qayta ishlatadi, shuningdek mijoz ulanishni uzsa yoki muddat o‘tsa, tugallanmagan vazifalarni avtomatik bekor qiladi.

Onlayn aloqa protokolining ta’rifi [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) da, HTTP xizmat asosi [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) da ko‘rsatilgan.

## Ishlatish misoli

`moon.pkg` ichida import qiling:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler` ni amalga oshiring va HTTP xizmati sifatida ulang:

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
      // Bir to‘plam ichida bir necha marta chaqirish bir xil olib chiquvchi natijasini baham ko‘radi
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head e’lon qilingach, javob boshliqlari va Cookie’larni xavfsiz yozish mumkin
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

// Marshrutizatorga ulang va to‘plamli ishlov berish parametrlarini sozlang
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Interfeys tavsifi

### Xizmat rejalashtirish va sozlamalari

- `RpcHandler`: server tomonidagi taqsimot xususiyati; `func_meta(func_id)` va asinxron `call(ctx, func_id, call_id, arg, tx)` ni o‘z ichiga oladi
- `FuncMeta`: funksiyaning statik rejalashtirish metama’lumotlari; `is_stream`, `writes_head` va `name` maydonlarini o‘z ichiga oladi, standart qiymatni `FuncMeta::default()` orqali yaratish mumkin
- `RpcConfig`: to‘plam chegaralari va muddat sozlamalari; `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` va `head_barrier_timeout_ms` ni o‘z ichiga oladi
- `RpcConfig::max_raw_len()`: metama’lumotlar xarajatlari ham hisobga olingan so‘rov tanasining bayt bo‘yicha yuqori chegarasini hisoblaydi
- `RpcService(handler, cfg?)`: `RpcHandler` ni `@srv.Service` sifatida o‘rab oladi, `PUT` usulidagi to‘plamli so‘rovlarni qabul qiladi va kadrlarni oqim tarzida qaytaradi
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: javob boshliqlarini yozish to‘sg‘ichi uchun standart kutilish muddati millisekundda

### To‘plam konteksti va olib chiquvchilar

- `Ctx(req, extra_li?, resp_headers?)`: bitta HTTP to‘plamli so‘rovi uchun umumiy ijro konteksti
- `Ctx::extract(key, loader)`: turli `ExtKey[T]` kaliti bo‘yicha `loader` ni bir to‘plam ichida faqat bir marta bajaradi, natija yoki xatoni keshlaydi
- `ExtKey()`: global miqyosda yagona to‘plamli olib chiquvchi tur kalitini ajratadi
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: asosiy so‘rov boshliqlari, domen nomi, tahlil qilingan mijoz IP manzili, so‘rov atributlari va atrof-muhit o‘zgaruvchilarini o‘qiydi
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: to‘plamli kengaytirilgan yukni yoki tekshirish kodi javobini tur bayti bo‘yicha o‘qiydi
- `Ctx::resp_headers()`: yozish to‘sg‘ichi bo‘shatilgach yuboriladigan javob boshliqlari to‘plamini oladi
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` yoki qarshi tomon manzilini tahlil qilish orqali olingan mijoz IP manzilini ajratadi, `to_string()` orqali satrga aylantiriladi
- `SetHeader(ctx)`: javob boshliqlarini yozish uchun `set(name, value)` va `append(name, value)` funksiyalarini taqdim etadi
- `SetCookie(ctx)`: `Set-Cookie` yozish uchun `set(attr)`, `set_max(name, value, domain?)` va `del(name, domain?)` funksiyalarini taqdim etadi

### Javob kadrlari va oqim tarzida yuborish

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: muvaffaqiyatli holat kadri va `icode` bilan kodlangan qaytariladigan qiymatni yuboradi
- `FrameTx::send_err(err)`: biznes xatosi kadri va `icode` bilan kodlangan xato qiymatini yuboradi
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: belgilangan protokol holat kadri yuboradi va yozish to‘sg‘ichini avtomatik bo‘shatadi
- `FrameTx::release_head()` / `FrameTx::is_closed()`: yozish to‘sg‘ichini qo‘l bilan bo‘shatadi yoki mijoz ulanishni uzganini tekshiradi
- `StreamTx(tx)`: `FrameTx` ni o‘rab oluvchi server tomonidagi oqimli yuboruvchi; `send(item)`, `send_raw(payload)` va `is_closed()` funksiyalarini taqdim etadi
- `StatusError`: olib chiquvchi yoki yordamchi mantiq tashlagan holatli istisno; `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` va `message()` funksiyalarini o‘z ichiga oladi
