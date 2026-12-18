# hix/captcha

`hix` RPC serveri üçün klik əsaslı CAPTCHA aralıq proqramı və xətt protokolu qablaşdırması.

HTTP marşrut aralıq proqramı quraşdırıldıqdan sonra `POST /captcha` sual göndərməsini avtomatik emal edir; RPC emal funksiyası `extract_captcha`-ı çağırdıqda isə toplu sorğunun genişləndirilmiş yükündən istifadəçi klik koordinatlarını ayırır, aşağı səviyyəli yoxlama funksiyasını çağırır, uğursuzluq və ya məlumatın olmaması halında isə avtomatik yeni sual və `Captcha` vəziyyət çərçivəsi göndərir.

Aşağı səviyyəli zərrəcik CAPTCHA mühərriki üçün [captcha](https://github.com/anydb-run/api/tree/main/captcha) bölməsinə, Valkey/Redis əsasında vəziyyətsiz toxum saxlama sistemi üçün isə [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) bölməsinə baxın.

## İstifadə nümunəsi

`moon.pkg` faylında daxil edin:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

CAPTCHA aralıq proqramını quraşdırın və qorunan RPC nöqtəsində yoxlamadan keçirin:

```moonbit
// Aşağı səviyyəli CAPTCHA nümunəsini başlat və aralıq proqramı quraşdır (varsayılan olaraq POST /captcha sorğularını dinləyir)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// İnsan-maşın yoxlaması tələb olunan RPC interfeysinin daxilində ayırıcı funksiyadan istifadə et
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## İnterfeys izahı

### Aralıq proqramı və ayırıcı

- `DEFAULT_CAPTCHA_PATH`: sual yaradılmasının varsayılan marşrut yolu `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: klik cavabının genişləndirilmiş yükü üçün icazə olunan maksimum bayt ölçüsü
- `CaptchaLayer(cap, path?)`: `@srv.Layer` interfeysini həyata keçirir, `POST <path>` sorğularını bloklayaraq `icode` kodlu sual qaytarır və `Cache-Control: no-store` başlığını təyin edir; eyni zamanda aşağı axındakı RPC üçün yoxlama arxa planını daxil edir
- `Captcha()`: CAPTCHA-nın keçdiyini bildirən nişan növü
- `extract_captcha(ctx)`: `ctx.captcha_answer()` vasitəsilə klik cavabını ayırır və yoxlayır (eyni partiyada yalnız bir dəfə yoxlama aparılır); cavab olmadıqda və ya yoxlama uğursuz olduqda yeni sual yaradır və kodlanmış yüklü `Status(Captcha, ...)` istisnası atır

### Xətt protokolu və kodlaşdırma köməkçiləri

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: sabit uzunluqlu, 16 baytlıq CAPTCHA toxumunu qablayan növ
- `WireKind` / `WireRound` / `WireChallenge`: frontend-dəki `Captcha.hix` ilə uyğunlaşdırılmış sual xətt protokolu strukturları; `icode_encode()` və `icode_decode(bytes, limit?)` funksiyalarını dəstəkləyir
- `ClickAnswer`: frontend tərəfindən göndərilən cavab strukturu; `seed` və `clicks` koordinatlar massivini ehtiva edir
- `encode_challenge(ch)`: `@captcha.Challenge` obyektini `WireChallenge` strukturuna çevirib bayt şəklində kodlaşdırır
- `decode_click_answer(bytes)`: müştəri cavabını ayıraraq `(seed, Array[@captcha.Click])` formatında qaytarır
