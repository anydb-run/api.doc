# hix/gen

Generator koda za RPC u alatu `hix`, koji iz izvornog koda API-ja na poslužitelju automatski generira kôd za distribuciju ruta u MoonBitu te stubove za pozive iz frontend JS-a/TS-a.

Pretražuje interfejse `pub async fn` u MoonBitu te tipove podataka `#icode._` u navedenom direktoriju, automatski dodjeljuje i trajno sprema stabilne numeričke ID-ove funkcija (zadržavajući placeholdere uklonjenim funkcijama), a pritom proizvodi enkodere/dekodere `icode`, adapter `RpcHandler` za poslužitelj te deklaracije tipova za frontend.

Runtime na poslužitelju vidite u [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), a definicija protokola u [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Način pokretanja

Ovaj se alat izgrađuje i pokreće isključivo za nativnu metu, a direktorij za pretraživanje i izlazni put zadaju se parametrima naredbenog retka:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Objašnjenje najčešće korištenih parametara naredbenog retka:

- `--api <dir>`: korijenski direktorij skupine API-ja za pretraživanje, zadano `api`
- `--gen <dir>`: izlazni direktorij za generirani kôd za distribuciju u MoonBitu, zadano `gen`
- `--js <dir>`: direktorij za generirani klijentski kôd u JS-u i `.d.ts`, zadano `web/ui`
- `--pkg-prefix <mod/path>`: potpuni modulski prefiks paketa za skupinu API-ja (obavezno, primjerice `anydb/api/demo/app/api`)
- `--write-pkg`: prisilno prepisuje `<gen>/moon.pkg` (zadano se datoteka stvara samo ako ne postoji)
- `-h` / `--help`: ispisuje upute za uporabu naredbenog retka

## Konvencije pretraživanja i generirani rezultati

### Prepoznata uloga parametara

Generator na temelju tipova parametara funkcije `pub async fn` automatski ubrizgava runtime kontekst ili dekodira parametre primljene preko mreže:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: ubrizgava kontekst zahtjeva te rukovatelje za zapisivanje odgovornih zaglavlja i Cookieja (pri izjavi `SetCookie` ili `SetHeader` automatski se postavlja `writes_head: true`)
- `@core.StreamTx[T]`: označava funkciju kao streaming endpoint (`is_stream: true`) i obuhvaća streaming odašiljač
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: prema potrebi ubrizgava asinkrone ekstraktore i generira odgovarajuće veze za provjeru autentičnosti ili CAPTCHA na frontendu
- Ostali uobičajeni parametri: obrađuju se kao ulazni parametri primljeni preko mreže te za njih se generira odgovarajući dekoder `icode`

### Opis generiranih datoteka

- `<api>/<group>/*.icode.mbt`: enkoderi i dekoderi za tipove označene s `#icode._` u izvornom kodu API-ja
- `<gen>/func.mbt`: trajno sprema preslikavanje konstanti `FUNC_<GROUP>_<FUNC>` te povijesne komentare `// removed: ...` kao placeholderi
- `<gen>/<group>.mbt` i `<gen>/<group>.icode.mbt`: implementacije `RpcHandler` po skupinama, konstruktori usluga i dekoderi za više parametara
- `<gen>/mount.mbt` i `<gen>/moon.pkg`: funkcija `mount` kojom se jednim pozivom montiraju sve rute `PUT /<group>` te popis ovisnosti paketa
- `<js>/<Group>.hix/api.js` i `api.d.ts`: enkoderi/dekoderi `icode` te interfejsi za pozive na frontendu, izlaz podaci po skupinama
