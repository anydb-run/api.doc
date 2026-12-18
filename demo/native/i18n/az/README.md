# demo/native

Nümunə tətbiqin nativ HTTP arxa plan giriş nöqtəsi; ikilik RPC interfeysi yönləndirməsi, doğrulama kodu ucu və nativ proseslərin texniki xidmət parametrləri üçün dəstək təqdim edir (statik faylları yerləşdirmir).

Xidmət işə salınarkən [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) modulu vasitəsilə araşdırma qoşmalarını qeydə alır, beləliklə nativ mühitdə [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) modulu ilə uyğun PostgreSQL və Valkey nasazlıq keçid araşdırma məntiqini icra edir.

Ön tərəf ilə birlikdə sınaqdan keçirmə (məsələn, `Captcha.hix`) üçün `~/rs/any/webc` qovluğunda `bun dev` əmrini işə salın və onu standart olaraq `18762` portunu dinləyən bu arxa plan xidməti ilə birlikdə istifadə edin.

## Konfiqurasiya parametrləri

Dinləmə ünvanını və arxa plana qoşulma hədəfini mühit dəyişənləri vasitəsilə idarə edin:

- `HOST` və `PORT`: dinləmə hostu və portu, standart dəyərlər `127.0.0.1` və `18762`

- `PG_URL` və `VK_URL`: isteğe uyğun PostgreSQL / Valkey bağlantı zənciri; virgül ilə ayrılmış bir neçə ekvivalent düyün ünvanını dəstəkləyir

- `REUSE_PORT` və `PIN_CPU`: portdan yenidən istifadə açarı və CPU nüvəsinə bağlama nömrəsi

- `CTRL_UDS` və `READY_FILE`: idarəetmə soketinin yolu və hazırlıq portu bildiriş faylı; sınaq ssenarilərinin xidmətin işə düşməsini sinxron gözləməsi üçün

## Quraşdırma və sınaq

```sh
# Nativ arxa planı kompilyasiya edin və işə salın (standart olaraq http://127.0.0.1:18762 ünvanında dinləyir)
moon run --target native demo/native

# demo/native və demo/cf modullarını əhatə edən başdan-ayağa sınaqları işə salın
bun test ./demo/test.js
```
