# hix/gen

`hix`-RPC-koodigeneraattori: luo palvelimen API-lähdekoodista automaattisesti MoonBit-reititysjakelukoodia sekä frontendin JS/TS-kutsupohjat.

Skannaa määritellyn hakemiston MoonBitin `pub async fn`-rajapinnat ja `#icode._`-datatyypit, varaa ja tallentaa pysyvät numerolliset funktio-ID:t (säilyttäen poistettujen funktioiden paikanvarausmerkinnät) sekä tuottaa `icode`-koodaajat ja -purkajat, palvelimen `RpcHandler`-sovitin ja frontendin tyyppilausumat.

Palvelimen ajonaikainen toteutus: [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), protokollamäärittely: [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Käynnistystapa

Työkalu rakennetaan ja ajetaan ainoastaan Native-kohdealustalla. Skannaushakemisto ja tulostuspolku määritetään komentoriviparametreilla:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Tärkeimpien komentoriviparametrien kuvaukset:

- `--api <dir>`: Skannattavan API-ryhmän juurihakemisto; oletusarvo `api`
- `--gen <dir>`: Tuotetun MoonBit-jakelukoodin tulostushakemisto; oletusarvo `gen`
- `--js <dir>`: Tuotetun JS- ja `.d.ts`-asiakaskoodin hakemisto; oletusarvo `web/ui`
- `--pkg-prefix <mod/path>`: API-ryhmän paketin täydellinen moduulietuliite (pakollinen, esim. `anydb/api/demo/app/api`)
- `--write-pkg`: Pakottaa tiedoston `<gen>/moon.pkg` yliajo (oletusarvoisesti luodaan vain, jos tiedostoa ei ole)
- `-h` / `--help`: Tulostaa komentorivin käyttöohjeet

## Skannaussopimukset ja tuotokset

### Tunnistettavat parametrien roolit

Generaattori syöttää `pub async fn`-funktion parametrien tyyppien perusteella automaattisesti ajonaikaisen kontekstin tai purkaa verkkoparametrit:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Syöttää pyynnön kontekstin sekä vastauksen otsikon ja evästeiden kirjoituskäsittelijät (kun `SetCookie` tai `SetHeader` määritellään, ominaisuus `writes_head: true` merkitään automaattisesti)
- `@core.StreamTx[T]`: Merkitsee funktion suoratoistopisteeksi (`is_stream: true`) ja käärii suoratoistolähettimen
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Syöttää tarvittaessa epäsynkronisia noutajia ja luo frontendiin vastaavat todennus- tai vahvennekoodin sitoumukset
- Muut tavanomaiset parametrit: käsitellään verkkosyöttöinä ja niille luodaan vastaavat `icode`-purkajat

### Tuotettujen tiedostojen kuvaukset

- `<api>/<group>/*.icode.mbt`: Luo koodaajat ja purkajat API-lähdekoodissa merkityille tyypeille `#icode._`
- `<gen>/func.mbt`: Tallentaa `FUNC_<GROUP>_<FUNC>`-vakioitten vastinnat sekä historialliset `// removed: ...`-paikanvarauskommentit
- `<gen>/<group>.mbt` ja `<gen>/<group>.icode.mbt`: Kunkin ryhmän `RpcHandler`-toteutukset, palvelinrakentajat ja moniparametriset purkajat
- `<gen>/mount.mbt` ja `<gen>/moon.pkg`: `mount`-funktio, joka rekisteröi yhdellä kertaa kaikki `PUT /<group>`-reitit, sekä paketin riippuvuusluettelo
- `<js>/<Group>.hix/api.js` ja `api.d.ts`: Ryhmittäin tuotetut frontendin `icode`-koodaajat, -purkajat ja kutsurajapinnat
