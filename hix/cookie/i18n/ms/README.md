# hix/cookie

Middleware penerbitan, pembaharuan automatik dan pengasingan identiti pengguna asinkron untuk Cookie peranti stateless (nama lalai `i`).

Setiap pengenal pasti peranti disandarkan daripada 16 bita rawak kriptografi dan 3 bita hari penerbitan sebagai rentetan base64url 26 aksara; lawatan pertama mengeluarkan secara automatik Cookie `HttpOnly` jangka panjang, pembaharuan berputar automatik selepas selang pembaharuan dicapai, dan menyokong muatan lembap ID sesi pengguna mengikut keperluan.

Jika anda perlu mengekstrak domain boleh didaftarkan eTLD+1 secara automatik berdasarkan Senarai Sufiks Awam untuk berkongsi Cookie merentasi subdomain, sila gunakan bersama [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Contoh Penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigurasikan middleware dan ekstrak identiti peranti serta pengguna dalam fungsi pemproses RPC:

```moonbit
// Bina middleware dengan callback pertanyaan identiti pengguna
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Mengembalikan 0UL bermaksud tetamu; bukan sifar bermaksud ID pengguna yang log masuk
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Ekstrak mengikut keperluan dalam fungsi pemproses RPC (keputusan dalam batch yang sama di-cache secara automatik)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Penerangan Antaramuka

### Middleware dan Dasar Domain

- `CookieI()`: Bina middleware Cookie peranti lalai (nama `"i"`, domain semasa sahaja, pembaharuan lalai 12 hari)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Bina dan gantung callback penafsiran identiti pengguna asinkron; yang terakhir menerima `@srv.Request` secara tambahan
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Konfigurasikan nama Cookie, dasar domain, atribut `Secure` dan sama ada mempercayai `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Tetapkan selang pembaharuan dan sumber jam
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Tetapkan atau gantikan penafsir identiti pengguna asinkron untuk insens sedia ada
- `CookieI::wrap(next)`: Terlaksanakan `@srv.Layer`, suntikan pengenal pasti peranti dan callback pertanyaan ke atribut permintaan serta tulis `Set-Cookie` mengikut keperluan
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Takrifan dasar `Domain` Host-Only, domain tetap atau penafsiran tersuai

### Pengasingan Identiti dan Jenis Data

- `extract_device(ctx)`: Ekstrak `DeviceId` batch semasa; jika middleware tidak digantung, jana pengenal pasti baharu secara sementara
- `extract_guest_uid(ctx)`: Seru callback pertanyaan yang telah dikonfigurasi untuk ekstrak `GuestUid` (tidak log masuk ialah `0`), dan kongsi cache dalam batch dengan `extract_uid`
- `extract_uid(ctx)`: Ekstrak `Uid` pengguna yang log masuk; jika pertanyaan mengembalikan `0`, lepaskan ralat status `NeedSignin`
- `DeviceId`: Menyediakan `to_bytes()`, `to_base64()` (kunci laluan 22 aksara), `is_new()` dan `is_renewed()`
- `Uid` / `GuestUid`: Jenis pembungkus identiti pengguna; diperolehi melalui `val()` sebagai pengenal pasti `UInt64`
- `CookieError`: Ralat pengesahan konfigurasi, mengandungi `BadDomain`, `BadName` dan `message()`

### Pembantu Pengekodan dan Pemalar

- `b64url_encode(data)` / `b64url_decode(str)`: Pengekodan dan penguraian base64url tanpa padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Fungsi pembantu normalisasi domain dan pengesahan sintaks
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Pemalar nama lalai Cookie, bilangan saat pembaharuan lalai, bilangan bita pengenal pasti peranti dan had jangka masa aktif
