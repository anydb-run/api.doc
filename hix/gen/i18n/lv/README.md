# hix/gen

`hix` RPC koda ģenerators, kas automātiski izveido MoonBit maršrutēšanas un sadales kodu un frontenda JS/TS izsaukumu stubus no servera API sākotnējā koda.

Skanē norādītajā direktorijā esošos MoonBit `pub async fn` saskarnes un `#icode._` datu tipus, automātiski piešķir un pastāvīgi saglabā stabilus skaitliskus funkciju ID (saglabājot jau dzēstu funkciju aizstājējus), kā arī izveido `icode` kodētājus un dekodētājus, servera `RpcHandler` adapteri un frontenda tipu deklarācijas.

Servera darbības laiku skatiet [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), protokola definīcijas — [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Darbināšana

Šis rīks tiek kompilēts un darbināts tikai mērķī Native; skanēšanas direktoriju un izvades ceļu norāda ar komandrindas parametriem:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Populārāko komandrindas parametru apraksti:

- `--api <dir>`: skanējamās API grupas saknes direktorija; noklusējuma vērtība — `api`
- `--gen <dir>`: izveidotā MoonBit sadales koda izvades direktorija; noklusējuma vērtība — `gen`
- `--js <dir>`: izveidotā JS un `.d.ts` klienta koda direktorija; noklusējuma vērtība — `web/ui`
- `--pkg-prefix <mod/path>`: API grupas pakotnes pilnais moduļa prefikss (obligāts, piemēram, `anydb/api/demo/app/api`)
- `--write-pkg`: piespiedu kārtā pārrakstīt `<gen>/moon.pkg` (noklusējuma gadījumā tas tiek izveidots tikai tad, ja šāds fails vēl nav)
- `-h` / `--help`: parādīt komandrindas lietošanas informāciju

## Skanēšanas konvencijas un izveidotie faili

### Atpazīstamo parametru nozīmes

Ģenerators, pamatojoties uz `pub async fn` parametru tipiem, automātiski injicē darbības laika kontekstu vai dekodē pārraides parametrus:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: injicē pieprasījuma kontekstu un atbildes galviņu/Cookie ierakstīšanas rokturus (deklarējot `SetCookie` vai `SetHeader`, automātiski tiek iestatīts `writes_head: true`)
- `@core.StreamTx[T]`: iezīmē funkciju kā straumes galapunktu (`is_stream: true`) un apvija straumes nosūtītāju
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: pēc vajadzības injicē asinhronus ekstraktorus un izveido frontenda saistījumus attiecīgajai autentifikācijai vai verifikācijas kodam
- Pārējie parastie parametri: tiek apstrādāti kā pārraides ieejas parametri un tiem tiek izveidots atbilstošs `icode` dekodētājs

### Izveidoto failu apraksts

- `<api>/<group>/*.icode.mbt`: izveido kodētājus un dekodētājus API sākotnējā kodā iezīmētajiem tipiem ar `#icode._`
- `<gen>/func.mbt`: pastāvīgi saglabā `FUNC_<GROUP>_<FUNC>` konstantu kartējumu un vēsturiskos `// removed: ...` aizstājējierakstu komentārus
- `<gen>/<group>.mbt` un `<gen>/<group>.icode.mbt`: katrai grupai tiek izveidots `RpcHandler` ieviešanas kods, pakalpojuma konstruktors un vairāku parametru dekodētājs
- `<gen>/mount.mbt` un `<gen>/moon.pkg`: viena komanda izveido `mount` funkciju, kas piesaista visus `PUT /<group>` maršrutus, kā arī pakotņu atkarību sarakstu
- `<js>/<Group>.hix/api.js` un `api.d.ts`: pēc grupām izveidoti frontenda `icode` kodētāji, dekodētāji un izsaukumu saskarnes
