# hix/core

runtime inti RPC sisi server `hix`, bertanggung jawab mendekode permintaan batch, menjadwalkan sub-panggilan secara konkuren, dan menulis kembali frame respons secara streaming sesuai urutan penyelesaian.

Mengoordinasikan penulisan `Set-Cookie` dan header respons melalui write barrier header respons, memakai cache konteks batch untuk menggunakan ulang hasil ekstraksi asinkron seperti identitas dan kode verifikasi dalam batch yang sama, serta secara otomatis membatalkan tugas yang belum selesai saat klien terputus atau terjadi timeout.

Definisi protokol komunikasi online dapat dilihat di [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), sedangkan fondasi layanan HTTP dapat dilihat di [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implementasikan `RpcHandler` dan pasang sebagai layanan HTTP:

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
      // Beberapa panggilan dalam batch yang sama berbagi hasil extractor yang sama
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Setelah mendeklarasikan writes_head, header respons dan Cookie dapat ditulis dengan aman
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

// Pasang ke router dan konfigurasikan parameter batch
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Deskripsi antarmuka

### Penjadwalan dan konfigurasi layanan

- `RpcHandler`: trait distribusi endpoint layanan, berisi `func_meta(func_id)` dan `call(ctx, func_id, call_id, arg, tx)` yang asinkron
- `FuncMeta`: metadata penjadwalan statis fungsi, berisi field `is_stream`, `writes_head`, dan `name`; nilai default dapat dibuat dengan `FuncMeta::default()`
- `RpcConfig`: konfigurasi batas batch dan timeout, mencakup `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms`, dan `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: menghitung batas atas ukuran byte body permintaan termasuk overhead metadata
- `RpcService(handler, cfg?)`: membungkus `RpcHandler` menjadi `@srv.Service`, menerima permintaan batch `PUT` dan mengembalikan frame secara streaming
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: timeout penantian default dalam milidetik untuk write barrier header respons

### Konteks batch dan extractor

- `Ctx(req, extra_li?, resp_headers?)`: konteks eksekusi yang dibagikan untuk satu permintaan batch HTTP
- `Ctx::extract(key, loader)`: berdasarkan key bertipe `ExtKey[T]`, menjalankan `loader` hanya sekali dalam batch yang sama lalu menyimpan hasil atau error ke cache
- `ExtKey()`: mengalokasikan key tipe extractor batch yang unik secara global
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: membaca header permintaan dasar, domain, IP klien yang telah diurai, atribut permintaan, dan variabel lingkungan
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: membaca payload ekstensi batch atau jawaban kode verifikasi berdasarkan byte tipe
- `Ctx::resp_headers()`: mendapatkan kumpulan header respons yang akan dikirim setelah write barrier dilepaskan
- `ClientIp` / `extract_client_ip(ctx)`: mengekstrak IP klien yang telah diproses oleh `@mw.RealIp` atau diurai dari alamat peer, `to_string()` mengubahnya menjadi string
- `SetHeader(ctx)`: menyediakan `set(name, value)` dan `append(name, value)` untuk menulis header respons
- `SetCookie(ctx)`: menyediakan `set(attr)`, `set_max(name, value, domain?)`, dan `del(name, domain?)` untuk menulis `Set-Cookie`

### Frame respons dan pengiriman streaming

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: mengirim frame status sukses beserta nilai kembalian yang dikodekan dengan `icode`
- `FrameTx::send_err(err)`: mengirim frame error bisnis beserta nilai error yang dikodekan dengan `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: mengirim frame status protokol yang ditentukan dan secara otomatis melepaskan write barrier
- `FrameTx::release_head()` / `FrameTx::is_closed()`: melepaskan write barrier secara manual atau memeriksa apakah klien sudah terputus
- `StreamTx(tx)`: pengirim streaming sisi server yang membungkus `FrameTx`, menyediakan `send(item)`, `send_raw(payload)`, dan `is_closed()`
- `StatusError`: pengecualian status yang dilemparkan oleh extractor atau logika pendukung, mencakup `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)`, dan `message()`
