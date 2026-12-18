# hix/core

`hix` server tərəfinin RPC əsas iş vaxtıdır; toplu sorğuları dekodlamaq, alt çağırışları paralel şəkildə planlaşdırmaq və cavab çərçivələrini tamamlanma ardıcıllığı ilə axın şəklində geri yazmaq üçün məsuliyyət daşıyır.

Cavab başlıqlarının yazma maneəsi vasitəsilə `Set-Cookie` ilə cavab başlıqlarının yazılmasını koordinasiya edir, eyni partiyadakı identifikasiya, doğrulama kodu və digər asinkron çıxarılma nəticələrini partiya konteksti keşi vasitəsilə yenidən istifadə edir, müştəri bağlantısı kəsiləndə və ya vaxt aşımı baş verəndə isə tamamlanmamış tapşırıqları avtomatik ləğv edir.

Onlayn rabitə protokolunun tərifləri üçün [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), HTTP xidmət bazası üçün isə [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) bölmələrinə baxın.

## İstifadə nümunəsi

`moon.pkg` faylında daxil edin:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler`-i həyata keçirin və HTTP xidməti kimi qoşun:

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
      // Eyni partiyada dəfələrlə edilən çağırışlar eyni çıxarıcı nəticəsini paylaşır
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head elan edildikdən sonra cavab başlıqları və Cookie-lər təhlükəsiz şəkildə yazıla bilər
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

// Router-a qoşun və partiyalaşdırma parametrlərini konfiqurasiya edin
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Arayüz izahı

### Xidmətin planlaşdırılması və konfiqurasiyası

- `RpcHandler`: server nöqtələrinin paylanma xüsusiyyətidir; `func_meta(func_id)` və asinkron `call(ctx, func_id, call_id, arg, tx)` metodlarını ehtiva edir
- `FuncMeta`: funksiyanın statik planlaşdırma metadatasıdır; `is_stream`, `writes_head` və `name` sahələrini ehtiva edir, standart dəyər `FuncMeta::default()` vasitəsilə yaradıla bilər
- `RpcConfig`: partiyalaşdırma məhdudiyyətləri və vaxt aşımı konfiqurasiyasıdır; `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` və `head_barrier_timeout_ms` sahələrini ehtiva edir
- `RpcConfig::max_raw_len()`: metadatanın əlavə xərclərini də daxil olmaqla sorğu gövdəsinin bayt cəhətdən maksimum ölçüsünü hesablayır
- `RpcService(handler, cfg?)`: `RpcHandler`-i `@srv.Service` kimi bükür, `PUT` toplu sorğularını qəbul edir və çərçivələri axın şəklində qaytarır
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: cavab başlıqlarının yazma maneəsinə gözlənilən standart vaxt aşımı millisekundu

### Partiya konteksti və çıxarıcı

- `Ctx(req, extra_li?, resp_headers?)`: bir HTTP toplu sorğusu üçün paylaşılan icra kontekstidir
- `Ctx::extract(key, loader)`: tipləşdirilmiş `ExtKey[T]` açarı əsasında eyni partiyada `loader`-i yalnız bir dəfə icra edir və nəticəni və ya səhvi keşdə saxlayır
- `ExtKey()`: qlobal olaraq unikal partiya çıxarıcısı növü açarı ayırır
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: alt sorğunun başlıqlarını, domen adını, təhlil edilmiş müştəri IP-sini, sorğu xüsusiyyətlərini və mühit dəyişənlərini oxuyur
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: tip baytlarına əsasən partiya genişləndirmə yükünü və ya doğrulama kodu cavabını oxuyur
- `Ctx::resp_headers()`: yazma maneəsi sərbəst buraxıldıqdan sonra göndəriləcək cavab başlıqları dəstini əldə edir
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` vasitəsilə və ya qarşı tərəf ünvanının təhlili ilə müştəri IP-sini çıxarır, `to_string()` vasitəsilə stringə çevrilir
- `SetHeader(ctx)`: cavab başlıqlarına yazmaq üçün `set(name, value)` və `append(name, value)` metodlarını təmin edir
- `SetCookie(ctx)`: `Set-Cookie` yazmaq üçün `set(attr)`, `set_max(name, value, domain?)` və `del(name, domain?)` metodlarını təmin edir

### Cavab çərçivələri və axınla göndərmə

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: uğurlu vəziyyət çərçivəsini və `icode` ilə kodlaşdırılmış qaytarılan dəyəri göndərir
- `FrameTx::send_err(err)`: biznes səhvi çərçivəsini və `icode` ilə kodlaşdırılmış səhv dəyərini göndərir
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: müəyyən edilmiş protokol vəziyyət çərçivəsini göndərir və yazma maneəsini avtomatik sərbəst buraxır
- `FrameTx::release_head()` / `FrameTx::is_closed()`: yazma maneəsini əl ilə sərbəst buraxır və ya müştərinin bağlantısının kəsilib-kəsilmədiyini yoxlayır
- `StreamTx(tx)`: `FrameTx`-i bükən server tərəfli axın göndəricisidir; `send(item)`, `send_raw(payload)` və `is_closed()` metodlarını təmin edir
- `StatusError`: çıxarıcıdan və ya köməkçi məntiqdən qaynaqlanan vəziyyət istisnasıdır; `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` və `message()` metodlarını ehtiva edir
