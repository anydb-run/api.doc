# hix/gen

`hix` RPC generator koda, koji automatski iz izvornog koda serverkog API-ja generiše MoonBit kod za raspodelu putanja i frontend JS/TS pozivne stubove.

Skenira MoonBit interfejse `pub async fn` i tipove podataka `#icode._` u navedenom direktorijumu, automatski dodeljuje i trajno čuva stabilne numeričke ID-ove funkcija (zadržavajući zamenljive oznake obrisanih funkcija), te istovremeno proizvodi `icode` enkodere/dekodere, server adapter `RpcHandler` i frontend deklaracije tipova.

Za vreme rada servera pogledajte [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), a za definiciju protokola [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Način pokretanja

Ovaj alat se gradi i pokreće isključivo za Native metu, a direktorijum za skeniranje i putanja do izlaza zadaju se preko parametara komandne linije:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Objašnjenje najčešće korišćenih parametara komandne linije:

- `--api <dir>`: korenski direktorijum grupe API-ja za skeniranje, podrazumevano `api`
- `--gen <dir>`: direktorijum izlaza za generisani MoonBit kod za raspodelu, podrazumevano `gen`
- `--js <dir>`: direktorijum za generisani JS i `.d.ts` klijentski kod, podrazumevano `web/ui`
- `--pkg-prefix <mod/path>`: puni modulski prefiks paketa grupe API-ja (obavezno, npr. `anydb/api/demo/app/api`)
- `--write-pkg`: prinudno prepisivanje `<gen>/moon.pkg` (podrazumevano se stvara samo ako datoteka ne postoji)
- `-h` / `--help`: prikaz uputstva za korišćenje komandne linije

## Konvencije skeniranja i proizvodi

### Prepoznate uloge parametara

Generator na osnovu tipova parametara funkcije `pub async fn` automatski ubrizgava kontekst vreme rada ili dekodira parametre sa linije:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: ubrizgava kontekst zahteva i rukovaoce za pisanje zaglavlja/Cookie odgovora (prilikom deklarisanja `SetCookie` ili `SetHeader` automatski se postavlja `writes_head: true`)
- `@core.StreamTx[T]`: označava funkciju kao strimnu tačku (`is_stream: true`) i obuhvata strimni odašiljač
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: po potrebi ubrizgava asinhorne ekstraktore i generiše odgovarajuće frontend vezu za autentikaciju ili CAPTCHA
- Ostali standardni parametri: obrađuju se kao ulazni parametri sa linije i generiše se odgovarajući `icode` dekoder

### Objašnjenje generisanih datoteka

- `<api>/<group>/*.icode.mbt`: generiše enkodere/dekodere za tipove označene sa `#icode._` u izvoru API-ja
- `<gen>/func.mbt`: trajno čuva preslikavanje konstanti `FUNC_<GROUP>_<FUNC>` i istorijske zamenljive oznake `// removed: ...`
- `<gen>/<group>.mbt` i `<gen>/<group>.icode.mbt`: implementacije `RpcHandler`, konstruktori servisa i dekoderi za više parametara za svaku grupu
- `<gen>/mount.mbt` i `<gen>/moon.pkg`: funkcija `mount` koja jednim potezom montira sve rute `PUT /<group>` i spisak zavisnosti paketa
- `<js>/<Group>.hix/api.js` i `api.d.ts`: frontend `icode` enkoder/dekoder i interfejsi za pozive, izlazni po grupama
