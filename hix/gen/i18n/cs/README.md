# hix/gen

Generátor kódu `hix` RPC, který automaticky vytváří ze zdrojového kódu serverového API distribuční kód MoonBit a výstupní stubs pro volání z front-endu v JS/TS.

Prohledává zadaný adresář a nachází rozhraní `pub async fn` v MoonBitu a datové typy `#icode._`, automaticky přiřazuje a trvale ukládá stabilní číselná ID funkcí (přičemž zachovává zástupná místa pro odstraněné funkce) a zároveň vytváří enkodér/dekodér `icode`, adaptér `RpcHandler` pro server a typové deklarace pro front-end.

Serverové běhové prostředí viz [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), definice protokolu viz [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Spuštění

Tento nástroj lze sestavit a spustit pouze pro nativní cíl; skenovaný adresář a výstupní cestu určíte pomocí parametrů příkazového řádku:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Vysvětlení běžně používaných parametrů příkazového řádku:

- `--api <dir>`: kořenový adresář skupin API ke skenování, výchozí hodnota `api`
- `--gen <dir>`: výstupní adresář pro generovaný distribuční kód MoonBit, výchozí hodnota `gen`
- `--js <dir>`: adresář pro generovaný klientský kód v JS a `.d.ts`, výchozí hodnota `web/ui`
- `--pkg-prefix <mod/path>`: úplný modulový prefix balíčku skupiny API (povinný, např. `anydb/api/demo/app/api`)
- `--write-pkg`: vynutí přepsání souboru `<gen>/moon.pkg` (výchozí: vytvořit pouze pokud neexistuje)
- `-h` / `--help`: zobrazí popis použití příkazového řádku

## Konvence skenování a výstupní soubory

### Rozpoznávané role parametrů

Generátor automaticky vstřikuje kontext běhového prostředí nebo dekóduje parametry z linky podle typu parametrů `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: vstřikuje kontext požadavku a obslužné rutiny pro zápis odpovědních hlaviček/Cookie (při deklaraci `SetCookie` nebo `SetHeader` se automaticky nastaví `writes_head: true`)
- `@core.StreamTx[T]`: označí funkci jako streamovací endpoint (`is_stream: true`) a zabalí ji do streamovacího odesílače
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: podle potřeby vstřikuje asynchronní extraktory a vytváří odpovídající vazby pro ověření nebo ověřovací kódy na front-endu
- Ostatní běžné parametry: zpracovávají se jako vstupní parametry z linky a vytváří se pro ně odpovídající dekodér `icode`

### Popis generovaných souborů

- `<api>/<group>/*.icode.mbt`: vytváří enkodéry a dekodéry pro typy označené `#icode._` ve zdrojovém kódu API
- `<gen>/func.mbt`: trvale ukládá mapování konstant `FUNC_<GROUP>_<FUNC>` a historické komentáře se zástupnými místy `// removed: ...`
- `<gen>/<group>.mbt` a `<gen>/<group>.icode.mbt`: implementace `RpcHandler`, konstruktory služeb a dekodéry pro více parametrů v jednotlivých skupinách
- `<gen>/mount.mbt` a `<gen>/moon.pkg`: funkce `mount` pro jednorázové namontování všech cest `PUT /<group>` a seznam závislostí balíčku
- `<js>/<Group>.hix/api.js` a `api.d.ts`: front-endní enkodér/dekodér `icode` a rozhraní pro volání, výstupní podle skupin
