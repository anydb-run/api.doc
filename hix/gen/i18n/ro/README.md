# hix/gen

Generator de cod RPC pentru `hix`, care generează automat codul de distribuție a rutelor MoonBit și scheletele de apel JS/TS pentru front-end, pornind de la codul sursă al API-ului de server.

Scanează interfețele MoonBit `pub async fn` și tipurile de date `#icode._` din directorul specificat, alocă și salvează automat ID-uri numerice stabile pentru funcții (păstrând marcatorii de loc pentru funcțiile șterse) și produce codificatorul/decodificatorul `icode`, adaptorul `RpcHandler` pentru server și declarațiile de tipuri pentru front-end.

Vezi [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) pentru runtime-ul serverului și [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) pentru definiția protocolului.

## Mod de rulare

Acest instrument se construiește și se execută doar pentru ținta Native; directorul de scanat și calea de ieșire se specifică prin parametri de linie de comandă:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Descrierea parametrilor de linie de comandă utilizați frecvent:

- `--api <dir>`: directorul rădăcină al grupului de API-uri de scanat, implicit `api`
- `--gen <dir>`: directorul de ieșire pentru codul de distribuție MoonBit generat, implicit `gen`
- `--js <dir>`: directorul pentru codul client JS și `.d.ts` generat, implicit `web/ui`
- `--pkg-prefix <mod/path>`: prefixul complet al modulului pentru pachetul grupului de API-uri (obligatoriu, de exemplu `anydb/api/demo/app/api`)
- `--write-pkg`: suprascrie forțat `<gen>/moon.pkg` (implicit, fișierul este creat doar dacă nu există)
- `-h` / `--help`: afișează informații despre utilizarea liniei de comandă

## Convenții de scanare și artefacte

### Rolurile parametrilor identificați

Generatorul injectează automat contextul de runtime sau decodifică parametrii de pe linie, în funcție de tipurile parametrilor din `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: injectează contextul cererii și handle-urile pentru scrierea antetelor/Cookie-urilor de răspuns (declararea `SetCookie` sau `SetHeader` marchează automat `writes_head: true`)
- `@core.StreamTx[T]`: marchează funcția ca endpoint de tip stream (`is_stream: true`) și încapsulează expeditorul de tip stream
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: injectează extractori asincroni la cerere și generează legăturile corespunzătoare pentru autentificare sau coduri de verificare pe front-end
- Ceilalți parametri obișnuiți: sunt tratați ca parametri de intrare de pe linie și se generează decodificatorul `icode` corespunzător

### Descrierea fișierelor generate

- `<api>/<group>/*.icode.mbt`: generează codificatoare/decodificatoare pentru tipurile marcate cu `#icode._` din codul sursă al API-ului
- `<gen>/func.mbt`: salvează maparea constantelor `FUNC_<GROUP>_<FUNC>` și comentariile istorice de tip marcator de loc `// removed: ...`
- `<gen>/<group>.mbt` și `<gen>/<group>.icode.mbt`: implementarea `RpcHandler`, constructorul de servicii și decodificatorul pentru mai mulți parametri pentru fiecare grup
- `<gen>/mount.mbt` și `<gen>/moon.pkg`: funcția `mount` care montează dintr-o singură comandă toate rutele `PUT /<group>` și lista de dependențe ale pachetului
- `<js>/<Group>.hix/api.js` și `api.d.ts`: codificatorul/decodificatorul `icode` și interfețele de apel pentru front-end, generate pe grupuri
