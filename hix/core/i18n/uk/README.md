# hix/core

Основний час роботи RPC-сервера `hix`, що відповідає за розкодування пакетних запитів, конкурентне планування підвикликів і потокове повернення кадрів відповідей у порядку завершення.

За допомогою бар'єра запису заголовків відповіді координує запис `Set-Cookie` та заголовків відповіді; через кеш контексту пакету повторно використовує результати асинхронного отримання даних, наприклад автентифікації та кодів підтвердження, у межах одного пакету й автоматично скасовує незавершені завдання під час розриву з'єднання або прострочення з боку клієнта.

Опис протоколу комунікації в мережі див. у [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), а основу HTTP-сервісу — у [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Приклад використання

Імпортуйте в `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Реалізуйте `RpcHandler` і зареєструйте його як HTTP-сервіс:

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
      // Багаторазові виклики в межах одного пакету спільно використовують результати того самого витягувача
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Після оголошення writes_head можна безпечно записувати заголовки відповіді та Cookie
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

// Зареєструйте в маршрутизаторі та налаштуйте параметри пакетної обробки
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Опис інтерфейсів

### Планування та налаштування сервісу

- `RpcHandler`: ознака розподілу кінцевих точок сервера, що містить `func_meta(func_id)` та асинхронний `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: статичні метадані планування функції, що містять поля `is_stream`, `writes_head` і `name`; для створення значення за замовчуванням можна скористатися `FuncMeta::default()`
- `RpcConfig`: налаштування обмежень пакету та таймаутів, що містить `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` і `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: обчислює верхню межу байтів тіла запиту з урахуванням накладних витрат на метадані
- `RpcService(handler, cfg?)`: інкапсулює `RpcHandler` у `@srv.Service`, приймає пакетні `PUT`-запити й потоково повертає кадри
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: тайма очікування за замовчуванням для бар'єра запису заголовків відповіді в мілісекундах

### Контекст пакету та витягувачі

- `Ctx(req, extra_li?, resp_headers?)`: контекст виконання, спільний для одного пакетного HTTP-запиту
- `Ctx::extract(key, loader)`: за типізованим ключом `ExtKey[T]` виконує `loader` лише один раз у межах пакету та кешує результат або помилку
- `ExtKey()`: виділяє глобально унікальний ключ типу для витягувача пакету
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: зчитує заголовки базового запиту, доменну назву, розпізнану IP-адресу клієнта, атрибути запиту та змінні середовища
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: зчитує розширене навантаження пакету або відповідь на капчу за типом байтів
- `Ctx::resp_headers()`: отримує набір заголовків відповіді, які буде надіслано після звільнення бар'єра запису
- `ClientIp` / `extract_client_ip(ctx)`: витягує IP-адресу клієнта, визначену через `@mw.RealIp` або розв'язання адреси протилежного боку; `to_string()` перетворює на рядок
- `SetHeader(ctx)`: надає методи `set(name, value)` і `append(name, value)` для запису заголовків відповіді
- `SetCookie(ctx)`: надає методи `set(attr)`, `set_max(name, value, domain?)` і `del(name, domain?)` для запису `Set-Cookie`

### Кадри відповідей і потокова відправка

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: надсилає кадр успішного стану та значення повернення з кодуванням `icode`
- `FrameTx::send_err(err)`: надсилає кадр службової помилки та значення помилки з кодуванням `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: надсилає кадр із зазначеним станом протоколу й автоматично звільняє бар'єр запису
- `FrameTx::release_head()` / `FrameTx::is_closed()`: вручну звільняє бар'єр запису або перевіряє, чи розірвано з'єднання з клієнтом
- `StreamTx(tx)`: інкапсулює `FrameTx` як потоковий відправник на стороні сервера й надає методи `send(item)`, `send_raw(payload)` і `is_closed()`
- `StatusError`: виняток стану, кинутий витягувачем або допоміжною логікою; містить `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` і `message()`
