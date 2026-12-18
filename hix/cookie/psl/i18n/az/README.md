# hix/cookie/psl

Ümumi suffix siyahısına əsaslanaraq qeydə alınmış domen adlarının ayrıştırılması və Cookie domen siyasəti genişləndirməsi.

Daxili qaydalar məcməsinə əsasən çoxsəviyeli ümumi suffixlər kənarlaşdırılır, portlar və qeyri-qanuni simvollar yoxlanılır, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) üçün alt-domenlər arasında Cookie-lərin avtomatik paylaşılmasını təmin edən `CookieDomain` siyasəti təqdim olunur.

## İstifadə nümunəsi

`moon.pkg` daxilində əlavə edin:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Sorğunun qeydə alınmış domen adını avtomatik çıxarın və cihaz Cookie-lərini paylaşın:

```moonbit
// api.example.com.cn-unun Cookie Domain qiymətini avtomatik olaraq example.com.cn kimi təyin edir
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Qeydə alınmış domen adını ayrıca ayrışdırıb yoxlayır
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## İnterfeys izahatı

- `auto_tld()`: Sorğunun domen adına əsasən qeydə alınmış domen eTLD+1 dinamik hesablayaraq `@cookie.CookieDomain` siyasətini qaytarır; tək etiketli domen, IP və ya saf ümumi suffixlə rast gəldikdə Host-Only-a düşür
- `fixed(domain)`: Daxilin qanuni, ümumi suffix olmayan qeydə alınmış domen olub-olmamasını yoxlayır; uğurlu olduqda sabit `@cookie.CookieDomain` yaradır, əks halda `@cookie.CookieError::BadDomain` xatası fırlatılır
- `registrable_domain(host)`: Normalizə edilmiş ev-mənzil adının (portun kənarlaşdırılması, son noqtdan təmizlənməsi və kiçik hərflərə çevrilməsi) eTLD+1 qiymətini hesablayır; daxil IP, localhost, saf ümumi suffix və ya sintaksis baxımından qeyri-düzgündürsə `None` qaytarır
