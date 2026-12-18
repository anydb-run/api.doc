# hix/core

Ядро времени выполнения серверного RPC `hix`: декодирование пакетных запросов, параллельное планирование подвызовов и потоковая запись фреймов ответов в порядке их завершения.

Координирует запись `Set-Cookie` и заголовков ответа через барьер записи заголовков; повторно использует из кэша контекста пакетного запроса результаты асинхронного извлечения данных (аутентификация, коды проверки и т. п.) в рамках одной партии; при разрыве соединения или истечении времени ожидания на стороне клиента автоматически отменяет незавершённые задачи.

Спецификация протокола связи приведена в [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), базовая реализация HTTP-сервиса — в [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Пример использования

Подключите в `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Реализуйте `RpcHandler` и зарегистрируйте его как HTTP-сервис:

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
      // Множественные вызовы в рамках одной партии используют общие результаты извлекателя
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // После объявления writes_head можно безопасно записывать заголовки ответа и Cookie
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

// Регистрация в маршрутизаторе и настройка параметров пакетной обработки
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Описание интерфейсов

### Планирование и настройка сервисов

- `RpcHandler`: характеристика распределения серверных точек, включающая `func_meta(func_id)` и асинхронный `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: статические метаданные планирования функций, содержащие поля `is_stream`, `writes_head` и `name`; значение по умолчанию создаётся через `FuncMeta::default()`
- `RpcConfig`: настройки ограничений пакетной обработки и времени ожидания, включающие `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` и `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: вычисляет верхний предел размера тела запроса в байтах с учётом накладных расходов на метаданные
- `RpcService(handler, cfg?)`: оборачивает `RpcHandler` в `@srv.Service`, принимает пакетные запросы методом `PUT` и потоково возвращает фреймы
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: значение по умолчанию (в мс) времени ожидания барьера записи заголовков ответа

### Контекст пакетного запроса и извлекатели

- `Ctx(req, extra_li?, resp_headers?)`: общий контекст выполнения для одного HTTP-запроса пакетной обработки
- `Ctx::extract(key, loader)`: для типизированного ключа `ExtKey[T]` выполняет `loader` лишь один раз в рамках партии и кэширует результат или ошибку
- `ExtKey()`: выделяет глобально уникальный типизированный ключ извлекателя пакетного запроса
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: чтение заголовков исходного запроса, доменного имени, определённого IP-адреса клиента, атрибутов запроса и переменных окружения
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: чтение расширенной полезной нагрузки пакетного запроса или ответа на проверку капчи по типу байтов
- `Ctx::resp_headers()`: возвращает набор заголовков ответа, которые будут отправлены после освобождения барьера записи
- `ClientIp` / `extract_client_ip(ctx)`: извлечение IP-адреса клиента, определённого через `@mw.RealIp` или по адресу удалённого узла; `to_string()` преобразует в строку
- `SetHeader(ctx)`: предоставляет методы `set(name, value)` и `append(name, value)` для записи заголовков ответа
- `SetCookie(ctx)`: предоставляет методы `set(attr)`, `set_max(name, value, domain?)` и `del(name, domain?)` для записи заголовка `Set-Cookie`

### Фреймы ответов и потоковая отправка

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: отправка фрейма успешного состояния и возвращаемого значения, закодированного через `icode`
- `FrameTx::send_err(err)`: отправка фрейма служебной ошибки и значения ошибки, закодированного через `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: отправка фрейма с указанным протокольным статусом и автоматическое освобождение барьера записи
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ручное освобождение барьера записи или проверка, не разорвано ли соединение с клиентом
- `StreamTx(tx)`: серверный потоковый отправитель, оборачивающий `FrameTx`; предоставляет методы `send(item)`, `send_raw(payload)` и `is_closed()`
- `StatusError`: исключение состояния, выбрасываемое извлекателем или вспомогательной логикой; включает `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` и `message()`
