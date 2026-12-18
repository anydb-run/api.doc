# hix/gen

Generator kode RPC orodja `hix`, ki iz izvorne kode API-ja na strežniku samodejno ustvari kodo za razdeljevanje poti v MoonBitu ter predhodne funkcije za klice iz JS/TS na odjemalcu.

Skenira vmesnike `pub async fn` in tipe podatkov `#icode._` v določenem imeniku, samodejno dodeli in trajno shrani stabilne številčne ID-je funkcij (pri čemer ohrani mesto že izbrisanih funkcij) ter hkrati ustvari kodirnik in dekodirnik `icode`, prilagoditelj `RpcHandler` za strežnik ter izjave tipov za odjemalec.

Časovni potek delovanja strežnika je opisan v [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), definicija protokola pa v [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Način izvajanja

Orodje se lahko ustvari in izvaja le za ciljno platformo Native; z ukaznimi parametri določite imenik za skeniranje in pot za izhodne datoteke:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Poglavitni parametri ukazne vrstice:

- `--api <dir>`: korenski imenik skupine API-jev za skeniranje; privzeto je `api`
- `--gen <dir>`: imenik, v katerega se izpiše ustvarjena koda za razdeljevanje v MoonBitu; privzeto je `gen`
- `--js <dir>`: imenik za ustvarjeno odjemaljsko kodo v JS in `.d.ts`; privzeto je `web/ui`
- `--pkg-prefix <mod/path>`: polni modulski predpon paketov skupin API-jev (obvezno, na primer `anydb/api/demo/app/api`)
- `--write-pkg`: prisilno prepisati `<gen>/moon.pkg` (privzeto se datoteka ustvari le, če ne obstaja)
- `-h` / `--help`: prikaže navodila za uporabo ukazne vrstice

## Konvencije skeniranja in ustvarjeni izdelki

### Prepoznane vloge parametrov

Generator glede na tipe parametrov funkcije `pub async fn` samodejno vbrizga kontekst časovnega poteka ali dekodira parametre, poslane prek omrežja:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: vbrizga kontekst zahtevka ter ročice za zapisovanje glav in piškotkov odgovora (ob deklaraciji `SetCookie` ali `SetHeader` se samodejno nastavi `writes_head: true`)
- `@core.StreamTx[T]`: funkcijo označi kot točko s pretokom (`is_stream: true`) in jo ovije s pošiljalcem pretoka
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: po potrebi vbrizga asinhroni izvlečnik ter ustvari ustrezno vezavo za avtentikacijo ali potrditveno kodo na odjemalcu
- Preostali običajni parametri: obravnavajo se kot vhodni parametri prek omrežja, zanje pa se ustvari ustrezen dekodirnik `icode`

### Opis ustvarjenih datotek

- `<api>/<group>/*.icode.mbt`: ustvari kodirnik in dekodirnik za tipe, označene z `#icode._` v izvorni kodi API-ja
- `<gen>/func.mbt`: trajno shrani preslikave konstant `FUNC_<GROUP>_<FUNC>` ter zgodovinske pripombe o rezerviranih mestih `// removed: ...`
- `<gen>/<group>.mbt` in `<gen>/<group>.icode.mbt`: vsebujejo implementacije `RpcHandler`, konstruktorje storitev in dekodirnike za več parametrov posamezne skupine
- `<gen>/mount.mbt` in `<gen>/moon.pkg`: vsebujeta funkcijo `mount`, ki z enim ukazom namesti vse poti `PUT /<group>`, ter seznam odvisnosti paketa
- `<js>/<Group>.hix/api.js` in `api.d.ts`: na ravni posamezne skupine izpišeta odjemaljski kodirnik in dekodirnik `icode` ter vmesnike za klice
