# hix/core

`hix` este motorul de rulare de bază pentru RPC-ul de pe partea de server, responsabil pentru decodarea cererilor în lot, planificarea concurentă a apelurilor subordonate și trimiterea secvențială a cadrelor de răspuns în ordinea finalizării.

Coordonează scrierea `Set-Cookie` și a antetelor de răspuns prin intermediul unei bariere de scriere a antetelor de răspuns; reutilizează rezultatele extragerii asincrone, cum ar fi identitatea și codurile de verificare, din același lot prin intermediul unui cache de context de lot; anulează automat sarcinile neterminate atunci când clientul se deconectează sau când expiră timpul de așteptare.

Definiția protocolului de comunicare online se găsește în [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), iar baza serviciului HTTP se găsește în [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementați `RpcHandler` și montați-l ca serviciu HTTP:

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
      // Apelurile multiple din același lot partajează același rezultat al extractorului
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // După declararea writes_head, antetele de răspuns și Cookie-urile pot fi scrise în siguranță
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

// Montați pe router și configurați parametrii de procesare în lot
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Descrierea interfețelor

### Planificarea și configurarea serviciului

- `RpcHandler`: caracteristicile de distribuție ale punctului final de server, incluzând `func_meta(func_id)` și `call(ctx, func_id, call_id, arg, tx)` asincron
- `FuncMeta`: metadate statice de planificare pentru funcții, conținând câmpurile `is_stream`, `writes_head` și `name`; valorile implicite pot fi construite cu `FuncMeta::default()`
- `RpcConfig`: configurarea limitelor de lot și a timpului de așteptare, incluzând `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` și `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: calculează limita superioară în octeți a corpului cererii, inclusiv overhead-ul de metadate
- `RpcService(handler, cfg?)`: încapsulează `RpcHandler` într-un `@srv.Service`, acceptând cereri HTTP în lot de tip `PUT` și returnând cadrele în mod secvențial
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: timpul de așteptare implicit în milisecunde pentru bariera de scriere a antetelor de răspuns

### Context de lot și extractoare

- `Ctx(req, extra_li?, resp_headers?)`: contextul de execuție partajat pentru o singură cerere HTTP în lot
- `Ctx::extract(key, loader)`: execută `loader` o singură dată în cadrul aceluiași lot pentru o cheie tipizată `ExtKey[T]`, cache-ând rezultatul sau eroarea
- `ExtKey()`: alocă o cheie unică la nivel global pentru tipul extractorului de lot
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: citesc antetele cererii subiacente, numele de domeniu, IP-ul clientului analizat, atributele cererii și variabilele de mediu
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: citesc, pe baza tipului de octeți, încărcătura extinsă a lotului sau răspunsul la codul de verificare
- `Ctx::resp_headers()`: obține colecția de antete de răspuns care vor fi trimise după eliberarea barierei de scriere
- `ClientIp` / `extract_client_ip(ctx)`: extrage IP-ul clientului, fie prin `@mw.RealIp`, fie prin analiza adresei de la distanță; `to_string()` îl convertește într-un șir de caractere
- `SetHeader(ctx)`: oferă `set(name, value)` și `append(name, value)` pentru scrierea antetelor de răspuns
- `SetCookie(ctx)`: oferă `set(attr)`, `set_max(name, value, domain?)` și `del(name, domain?)` pentru scrierea `Set-Cookie`

### Cadre de răspuns și trimitere secvențială

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: trimit un cadru de stare de succes și, respectiv, o valoare de returnare codificată în `icode`
- `FrameTx::send_err(err)`: trimite un cadru de eroare de business și o valoare de eroare codificată în `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: trimit un cadru de stare specificat de protocol și eliberează automat bariera de scriere
- `FrameTx::release_head()` / `FrameTx::is_closed()`: eliberează manual bariera de scriere sau verifică dacă clientul s-a deconectat deja
- `StreamTx(tx)`: încapsulează `FrameTx` ca un emițător secvențial pe partea de server, oferind `send(item)`, `send_raw(payload)` și `is_closed()`
- `StatusError`: excepție de stare aruncată de extractoare sau de logica auxiliară, conținând `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` și `message()`
