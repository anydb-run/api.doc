# hix/core

`hix` ialah masa jalan teras RPC pelayan, yang bertanggungjawab menyahkod permintaan berkelompok, menjadualkan panggilan sub secara serentak dan menulis balik bingkai respons secara penstriman mengikut urutan siap.

Menyelaraskan penulisan `Set-Cookie` dan pengepala respons melalui penghadang penulisan pengepala respons; melalui cache konteks berkelompok, menggunakan semula hasil pengekstrakan asinkron seperti identiti dan kod pengesahan dalam kelompok yang sama, serta membatalkan tugas yang belum selesai secara automatik apabila klien terputus atau tamat masa.

Definisi protokol komunikasi dalam talian boleh dilihat di [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), manakala asas perkhidmatan HTTP di [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Contoh penggunaan

Import dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Laksanakan `RpcHandler` dan pasang sebagai perkhidmatan HTTP:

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
      // Pelbagai panggilan dalam kelompok yang sama berkongsi hasil pengekstrak yang sama
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Selepas mengisytiharkan writes_head, pengepala respons dan Cookie boleh ditulis dengan selamat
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

// Pasang pada penghala dan konfigurasikan parameter pemprosesan berkelompok
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Penerangan antara muka

### Penjadualan dan konfigurasi perkhidmatan

- `RpcHandler`: ciri pengedaran titik akhir pelayan, mengandungi `func_meta(func_id)` dan `call(ctx, func_id, call_id, arg, tx)` yang asinkron
- `FuncMeta`: metadata penjadualan statik fungsi, mengandungi medan `is_stream`, `writes_head` dan `name`; nilai lalai boleh dibina dengan `FuncMeta::default()`
- `RpcConfig`: konfigurasi had berkelompok dan tamat masa, mengandungi `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` dan `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: mengira had maksimum bait badan permintaan termasuk overhed metadata
- `RpcService(handler, cfg?)`: membungkus `RpcHandler` sebagai `@srv.Service`, menerima permintaan berkelompok `PUT` dan mengembalikan bingkai secara penstriman
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: tamat masa menunggu lalai dalam milisaat untuk penghadang penulisan pengepala respons

### Konteks berkelompok dan pengekstrak

- `Ctx(req, extra_li?, resp_headers?)`: konteks pelaksanaan yang dikongsi oleh satu permintaan berkelompok HTTP
- `Ctx::extract(key, loader)`: mengikut kunci bertipe `ExtKey[T]`, melaksanakan `loader` hanya sekali dalam kelompok yang sama dan menyimpan hasil atau ralat dalam cache
- `ExtKey()`: memperuntukkan kunci jenis pengekstrak berkelompok yang unik secara global
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: membaca pengepala permintaan asas, nama hos, IP klien yang telah dianalisis, atribut permintaan dan pemboleh ubah persekitaran
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: membaca muatan lanjutan berkelompok atau jawapan kod pengesahan mengikut jenis bait
- `Ctx::resp_headers()`: mendapatkan koleksi pengepala respons yang akan dihantar selepas penghadang penulisan dilepaskan
- `ClientIp` / `extract_client_ip(ctx)`: mengekstrak IP klien yang dianalisis melalui `@mw.RealIp` atau alamat rakan sebaya; `to_string()` menukarkannya kepada rentetan
- `SetHeader(ctx)`: menyediakan `set(name, value)` dan `append(name, value)` untuk menulis pengepala respons
- `SetCookie(ctx)`: menyediakan `set(attr)`, `set_max(name, value, domain?)` dan `del(name, domain?)` untuk menulis `Set-Cookie`

### Bingkai respons dan penghantaran penstriman

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: menghantar bingkai status berjaya dan nilai pulangan yang dikodkan dengan `icode`
- `FrameTx::send_err(err)`: menghantar bingkai ralat perniagaan dan nilai ralat yang dikodkan dengan `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: menghantar bingkai status protokol yang ditentukan dan melepaskan penghadang penulisan secara automatik
- `FrameTx::release_head()` / `FrameTx::is_closed()`: melepaskan penghadang penulisan secara manual atau mengesan sama ada klien telah terputus
- `StreamTx(tx)`: penghantar penstriman bahagian pelayan yang membungkus `FrameTx`, menyediakan `send(item)`, `send_raw(payload)` dan `is_closed()`
- `StatusError`: pengecualian status yang dilontarkan oleh pengekstrak atau logik bantuan, mengandungi `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` dan `message()`
