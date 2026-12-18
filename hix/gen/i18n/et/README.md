# hix/gen

`hix` RPC-koodi genereerija, mis genereerib serveri API lähtekoodist automaatselt MoonBiti ruuteri jaotuskoodi ning frontendi JS/TS kutseskeletid.

Skaneerib määratud kataloogi MoonBiti `pub async fn` liidesed ja `#icode._` andmetüübid, määrab automaatselt ning salvestab püsivaid numbripõhiseid funktsiooni-ID-sid (säilitades kustutatud funktsioonide hoidlakohad) ning toodab samal ajal `icode` kodeerija/dekodeerija, serveri `RpcHandler` adapteri ja frontendi tüübidelaratsioonid.

Serveri käituskeskkond: [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), protokolli määratlus: [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Käivitamine

Tööriist töötab ainult Native sihtmärgi korral; skaneerimiskataloog ja väljundtee määratakse käsurea parameetritega:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Levinud käsurea parameetrite kirjeldus:

- `--api <dir>`: skaneeritava API-grupi juurkataloog, vaikimisi `api`
- `--gen <dir>`: genereeritava MoonBiti jaotuskoodi väljundkataloog, vaikimisi `gen`
- `--js <dir>`: genereeritava JS-i ja `.d.ts` kliendikoodi kataloog, vaikimisi `web/ui`
- `--pkg-prefix <mod/path>`: API-grupi paketi täielik moodulieesliide (kohustuslik, näiteks `anydb/api/demo/app/api`)
- `--write-pkg`: sunnib faili `<gen>/moon.pkg` ülevkirjutamist (vaikimisi luuakse see ainult siis, kui see puudub)
- `-h` / `--help`: kuvab käsurea kasutusjuhendi

## Skaneerimisreeglid ja väljundfailid

### Tuvastatavate parameetrite rollid

Generaator süstitab `pub async fn` parameetrite tüüpide põhjal automaatselt käituskeskkonna konteksti või dekodeerib võrgusaadetud parameetrid:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: süstitakse päringu kontekst ning vastuse päiste/Cookie kirjutamise käsitlejad (deklaratsioon `SetCookie` või `SetHeader` märgib automaatselt `writes_head: true`)
- `@core.StreamTx[T]`: märgib funktsiooni voogliideseks (`is_stream: true`) ning ümbritseb selle voogsaatjaga
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: süstitakse vajadusel asünkroonsed ekstraheerijad ning genereeritakse frontendi vastavad autentimis- või kontrollkoodi sidumised
- Ülejäänud tavalised parameetrid: töödeldakse võrgusaadetud sisendparameetritena ning genereeritakse neile vastav `icode` dekodeerija

### Genereeritavate failide kirjeldus

- `<api>/<group>/*.icode.mbt`: genereerib API lähtekoodis märgistega `#icode._` tüüpidele kodeerija/dekodeerija
- `<gen>/func.mbt`: salvestab püsivalt `FUNC_<GROUP>_<FUNC>` konstantide kaardistuse ning ajaloolised hoidlakohakommentaarid kujul `// removed: ...`
- `<gen>/<group>.mbt` ja `<gen>/<group>.icode.mbt`: iga grupi `RpcHandler` rakendus, teenusekonstruktorid ja mitme parameetri dekodeerijad
- `<gen>/mount.mbt` ja `<gen>/moon.pkg`: ühe käiguga kõik `PUT /<group>` ruuterid ühendav `mount` funktsioon ning pakettide sõltuvuste loend
- `<js>/<Group>.hix/api.js` ja `api.d.ts`: grupipõhiselt väljundatavad frontendi `icode` kodeerija/dekodeerija ning kutseliidesed
