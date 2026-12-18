# hix/gen

`hix` RPC kod generatori: server API manba kodidan MoonBit yo'llash kodini hamda frontend JS/TS chaqiruv stublarini avtomatik yaratadi.

Belgilangan katalogdagi MoonBit `pub async fn` interfeislari va `#icode._` ma'lumot turlarini skanerlaydi, barqaror sonli funksiya IDlarini avtomatik ajratib doimiy saqlaydi (o'chirilgan funksiyalar uchun joy egallagichlar saqlanadi), shuningdek `icode` kodlash-dekodlash vositalarini, server `RpcHandler` adapterini va frontend tur deklaratsiyalarini yaratadi.

Server ish vaqti qismi [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) da, protokol ta'rifi [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) da ko'rsatilgan.

## Ishga tushirish usuli

Ushbu vosita faqat Native maqsadida qurilib ishlaydi; skanerlanadigan katalog va chiqish yo'li komanda satri parametrlari orqali belgilanadi:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Ko'p ishlatiladigan komanda satri parametrlari:

- `--api <dir>`: skanerlanadigan API guruhlari ildiz katalogi, standart qiymat — `api`
- `--gen <dir>`: yaratiladigan MoonBit yo'llash kodi chiqish katalogi, standart qiymat — `gen`
- `--js <dir>`: yaratiladigan JS va `.d.ts` mijozlik kodi katalogi, standart qiymat — `web/ui`
- `--pkg-prefix <mod/path>`: API guruh paketining to'liq modul prefiksi (majburiy, masalan, `anydb/api/demo/app/api`)
- `--write-pkg`: `<gen>/moon.pkg` faylini majburiy yozib qo'yadi (standartda u faqat mavjud bo'lmaganda yaratiladi)
- `-h` / `--help`: komanda satridan foydalanish ko'rsatmalarini chiqaradi

## Skanerlash qoidalari va chiqish fayllari

### Aniqlanadigan parametr rollari

Generator `pub async fn` parametr turlariga qarab ish vaqti kontekstini avtomatik kiritadi yoki tarmoqdan kelgan parametrlarni dekodlaydi:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: so'rov kontekstini hamda javob boshlari/Cookie yozish handlelarini kiritadi (`SetCookie` yoki `SetHeader` deklaratsiya qilinganda `writes_head: true` belgisi avtomatik qo'yiladi)
- `@core.StreamTx[T]`: funksiyani oqimli tugun sifatida belgilaydi (`is_stream: true`) va oqimli yuboruvchini o'rab oladi
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: ehtiyojga qarab asinxron ekstraktorlarni kiritadi hamda frontend tomonidagi tegishli avtorizatsiya yoki tasdiqlash kodi bog'lanishlarini yaratadi
- Qolgan oddiy parametrlar: tarmoqdan kelgan kirish parametrlari sifatida qayta ishlanadi va ularga mos `icode` dekodlash vositasi yaratiladi

### Yaratiladigan fayllar tavsifi

- `<api>/<group>/*.icode.mbt`: API manba kodida `#icode._` bilan belgilangan turlar uchun kodlash-dekodlash vositalarini yaratadi
- `<gen>/func.mbt`: `FUNC_<GROUP>_<FUNC>` konstanta moslamalarini hamda `// removed: ...` tarixiy joy egallagich izohlarini saqlab qoladi
- `<gen>/<group>.mbt` va `<gen>/<group>.icode.mbt`: har bir guruh uchun `RpcHandler` amalga oshirishlari, xizmat konstruktorlari va ko'p parametrli dekodlash vositalari
- `<gen>/mount.mbt` va `<gen>/moon.pkg`: bitta buyruq bilan barcha `PUT /<group>` yo'llarini ulovchi `mount` funksiyasi hamda paket bog'liqliklari ro'yxati
- `<js>/<Group>.hix/api.js` va `api.d.ts`: guruhlar bo'yicha frontend `icode` kodlash-dekodlash va chaqiruv interfeyslari
