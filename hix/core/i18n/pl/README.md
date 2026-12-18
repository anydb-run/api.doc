# hix/core

`hix` — rdzeń czasu uruchomienia RPC po stronie serwera, odpowiedzialny za dekodowanie żądań wsadowych, współbieżne planowanie wywołań podrzędnych oraz strumieniowe zapisywanie ramek odpowiedzi w kolejności ich ukończenia.

Za pomocą bariery zapisu nagłówków odpowiedzi koordynuje zapis `Set-Cookie` i nagłówków odpowiedzi; wykorzystuje bufor kontekstu wsadowego do ponownego użycia wyników asynchronicznego pobierania danych uwierzytelniających, kodów weryfikacyjnych itp. w ramach tej samej partii, a także automatycznie anuluje niezakończone zadania w przypadku rozłączenia klienta lub przekroczenia czasu oczekiwania.

Definicję protokołu komunikacji produkcyjnej można znaleźć w [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), a podstawę usługi HTTP w [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Przykład użycia

Importuj w `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Zaimplementuj `RpcHandler` i zamontuj jako usługę HTTP:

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
      // Wielokrotne wywołania w ramach tej samej partii współdzielą wynik tego samego ekstraktora
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Po zadeklarowaniu writes_head można bezpiecznie zapisywać nagłówki odpowiedzi i pliki cookie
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

// Zamontuj w routerze i skonfiguruj parametry przetwarzania wsadowego
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Opis interfejsu

### Planowanie i konfiguracja usługi

- `RpcHandler`: cechy dystrybucji punktów końcowych serwera, obejmujące `func_meta(func_id)` oraz asynchroniczne `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: statyczne metadane planowania funkcji, zawierające pola `is_stream`, `writes_head` i `name`; domyślne wartości można utworzyć za pomocą `FuncMeta::default()`
- `RpcConfig`: konfiguracja limitów wsadowych i przekroczeń czasu, obejmująca `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` oraz `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: oblicza maksymalną liczbę bajtów ciała żądania, wliczając narzut metadanych
- `RpcService(handler, cfg?)`: opakowuje `RpcHandler` jako `@srv.Service`, obsługuje wsadowe żądania `PUT` i strumieniowo zwraca ramki
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: domyślny czas oczekiwania w milisekundach dla bariery zapisu nagłówków odpowiedzi

### Kontekst wsadowy i ekstraktory

- `Ctx(req, extra_li?, resp_headers?)`: współdzielony kontekst wykonania dla pojedynczego wsadowego żądania HTTP
- `Ctx::extract(key, loader)`: dla danego klawisza typowanego `ExtKey[T]` wykonuje `loader` tylko raz w ramach tej samej partii i buforuje wynik lub błąd
- `ExtKey()`: przydziela globalnie unikalny klawisz typu dla ekstraktora wsadowego
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: odczytują odpowiednio nagłówki bazowego żądania, domenę, zinterpretowany adres IP klienta, atrybuty żądania oraz zmienne środowiskowe
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: odczytują rozszerzoną zawartość wsadową lub odpowiedź na kod weryfikacyjny zgodnie z typem bajtowym
- `Ctx::resp_headers()`: zwracają zbiór nagłówków odpowiedzi, które zostaną wysłane po zwolnieniu bariery zapisu
- `ClientIp` / `extract_client_ip(ctx)`: pobierają adres IP klienta na podstawie `@mw.RealIp` lub adresu zdalnego; `to_string()` konwertuje go na ciąg znaków
- `SetHeader(ctx)`: udostępnia metody `set(name, value)` i `append(name, value)` do zapisu nagłówków odpowiedzi
- `SetCookie(ctx)`: udostępnia metody `set(attr)`, `set_max(name, value, domain?)` oraz `del(name, domain?)` do zapisu nagłówka `Set-Cookie`

### Ramki odpowiedzi i wysyłanie strumieniowe

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: wysyłają ramkę ze statusem sukcesu oraz wartość zwracaną zakodowaną jako `icode`
- `FrameTx::send_err(err)`: wysyła ramkę z błędem biznesowym oraz wartość błędu zakodowaną jako `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: wysyłają ramkę o określonym stanie protokołu i automatycznie zwalniają barierę zapisu
- `FrameTx::release_head()` / `FrameTx::is_closed()`: ręcznie zwalniają barierę zapisu lub sprawdzają, czy klient został rozłączony
- `StreamTx(tx)`: opakowuje `FrameTx` jako strumieniowy wysyłacz po stronie serwera, udostępniając `send(item)`, `send_raw(payload)` oraz `is_closed()`
- `StatusError`: wyjątek stanu rzucany przez ekstraktor lub logikę pomocniczą; zawiera `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` oraz `message()`
