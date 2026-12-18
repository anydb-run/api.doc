# demo/db

`native`, `wasm` və `wasm-gc` hədəfləri üçün verilənlər bazası və keş aşkarlaması uyğunlaşdırma kitabxanası; komanda sətiri yerli xidməti ilə kənar funksiya giriş nöqtəsi arasındakı təkrarlanan qoşulma kodunu aradan qaldırmaq üçün nəzərdə tutulub.

O, PostgreSQL və Valkey üçün qarşı tərəf qoşulma və aşkarlama reallaşdırılmalarını [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe) yoluna qeydiyyata alır, beləliklə əsas biznes paketi heç bir verilənlər bazası müştəri asılılığı saxlamır.

## İstifadə və interfeys

Host giriş paketinin `moon.pkg` faylına daxil edildikdən sonra xidmətin başladılması mərhələsində bir dəfə qeydiyyata almaq kifayətdir:

```moonbit
// Xidmətin ilkinləşdirilməsi zamanı verilənlər bazası və keş aşkarlama qarmaqlarını qeydiyyata alın
@demo_db.register()

// Aşkarlamaya başlamaq üçün qoşulma zəncirini birbaşa ötürə bilərsiniz (virgül ilə ayrılmış bir neçə qarşı tərəf düyün ünvanı dəstəklənir)
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Interfeysin qaytardığı qiymətlər aşağıdakı qaydada formalaşır:

- Giriş boş olduqda və ya yalnız boş elementlərdən ibarət olduqda `"skipped"` qaytarılır

- Bütün qarşı tərəf düyünləri ardıcıl şəkildə təhlil edilir və `@pg.PeerClient::connect` (`SELECT version()` sorğusunu icra edir) və ya `@vk.PeerClient::connect` (`@vk.ping` sorğusunu icra edir) çağırılır; ilk düyün əlçatmaz olduqda avtomatik olaraq növbəti düyünə keçilir

- Aşkarlama uğurlu olduqda `"ok: <serverdən qaytarılan mətn>"`, uğursuz olduqda isə `"err: <səhv mesajı>"` qaytarılır

Daha çox qoşulma parametri (məsələn, TLS, vaxt həddi və autentifikasiya) [pg](https://atomgit.com/anydb/api/tree/main/pg) və [vk](https://atomgit.com/anydb/api/tree/main/vk) paketlərinin URI təhlilçilərindən istifadə olunur.
