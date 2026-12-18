# hix/gen

`hix` RPC kodu yaradıcısı server API mənbə kodundan MoonBit marşrutlaşdırma paylama kodunu və frontend JS/TS çağırış skeletlərini avtomatik yaradır.

Göstərilən kataloqdakı MoonBit `pub async fn` interfeyslərini və `#icode._` məlumat tiplərini skan edərək sabit rəqəmsal funksiya ID-lərini avtomatik təyin edir və saxlayır (artıq silinmiş funksiyalar üçün yer tutan qeydləri qoruyur), eyni zamanda `icode` kodlaşdırma/çözücü, server tərəfli `RpcHandler` adapteri və frontend tip bəyanları yaradır.

Server tərəfli işləmə zamanı üçün [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), protokol tərifləri üçün isə [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) sənədinə baxın.

## İşəsalma qaydası

Bu alət yalnız Native hədəfində qurulub işləyir və skan ediləcək kataloqu, çıxış yolunu komanda sətiri parametrləri ilə təyin edir:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Tez istifadə olunan komanda sətiri parametrlərinin izahı:

- `--api <dir>`: Skan ediləcək API qruplarının kök kataloqu; standart dəyər `api`
- `--gen <dir>`: Yaradılan MoonBit paylama kodunun çıxış kataloqu; standart dəyər `gen`
- `--js <dir>`: Yaradılan JS və `.d.ts` müştəri kodlarının kataloqu; standart dəyər `web/ui`
- `--pkg-prefix <mod/path>`: API qrupu paketinin tam modul prefiksi (məcburidir, məsələn `anydb/api/demo/app/api`)
- `--write-pkg`: `<gen>/moon.pkg` faylını məcburi yenidən yazır (standart olaraq bu fayl yalnız mövcud olmadıqda yaradılır)
- `-h` / `--help`: Komanda sətiri istifadə qaydalarını çap edir

## Skan qaydaları və hasil olunan fayllar

### Tanınan parametrlərin rolları

Yaradıcı `pub async fn` funksiyalarının parametrlərinin tiplərinə əsasən işləmə zamanı kontekstini avtomatik daxil edir və ya onlayn parametrləri çözücüləyir:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Sorğu kontekstini və cavab başlıqları/Cookie yazma əlçatmazlıqlarını daxil edir (`SetCookie` və ya `SetHeader` bəyan edildikdə avtomatik olaraq `writes_head: true` işarəsi qoyulur)
- `@core.StreamTx[T]`: Funksiyanı axın nöqtəsi kimi işarələyir (`is_stream: true`) və axın göndəricisini bükür
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Tələb olunduğu halda asinkron çıxarıcıları daxil edir və frontend tərəfində müvafiq autentifikasiya və ya doğrulama kodu bağlamalarını yaradır
- Qalan adi parametrlər: Onlayn giriş parametrləri kimi emal edilir və müvafiq `icode` çözücü yaradılır

### Yaradılan faylların izahı

- `<api>/<group>/*.icode.mbt`: API mənbə kodunda `#icode._` ilə işarələnmiş tiplər üçün kodlaşdırma/çözücülər yaradır
- `<gen>/func.mbt`: `FUNC_<GROUP>_<FUNC>` sabitləri üçün əlaqələndirməni və `// removed: ...` tarixi yer tutan şərhləri saxlayır
- `<gen>/<group>.mbt` və `<gen>/<group>.icode.mbt`: Hər qrup üçün `RpcHandler` reallaşdırmaları, xidmət konstruktoru və çoxparametrli çözücülər
- `<gen>/mount.mbt` və `<gen>/moon.pkg`: Bütün `PUT /<group>` marşrutlarını birbaşa qoşan `mount` funksiyası və paket asılılıqları siyahısı
- `<js>/<Group>.hix/api.js` və `api.d.ts`: Qruplar üzrə frontend `icode` kodlaşdırma/çözücü və çağırış interfeysləri
