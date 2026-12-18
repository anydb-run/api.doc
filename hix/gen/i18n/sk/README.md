# hix/gen

`hix` generátor kódu RPC, ktorý automaticky vytvára z zdrojového kódu serverového API distribučný kód MoonBit pre routovanie a výzvy JS/TS na strane klienta.

Prehľadáva v zadanom adresári rozhrania MoonBit `pub async fn` a dátové typy `#icode._`, automaticky prideľuje a trvalo ukladá stabilné číselné ID funkcií (pričom zachováva zástupné značky odstránených funkcií) a zároveň vytvára enkódery/dekódery `icode`, adaptér `RpcHandler` na strane servera a typové deklarácie na strane klienta.

Serverový runtime pozri [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), definícia protokolu pozri [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Spôsob spustenia

Nástroj sa kompiluje a spúšťa iba pre cieľ Native; skenovaný adresár a výstupnú cestu určujete pomocou parametrov príkazového riadka:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Popis bežných parametrov príkazového riadka:

- `--api <dir>`: koreňový adresár skupiny API určený na prehľadanie, predvolene `api`
- `--gen <dir>`: výstupný adresár generovaného distribučného kódu MoonBit, predvolene `gen`
- `--js <dir>`: adresár generovaného kódu klienta v JS a `.d.ts`, predvolene `web/ui`
- `--pkg-prefix <mod/path>`: úplný modulový prefix balíka skupiny API (povinný, napr. `anydb/api/demo/app/api`)
- `--write-pkg`: vynúti prepísanie `<gen>/moon.pkg` (predvolene sa vytvorí iba vtedy, keď súbor neexistuje)
- `-h` / `--help`: zobrazí informácie o používaní príkazového riadka

## Konvencie prehľadávania a výstupy

### Rozpoznané úlohy parametrov

Generátor podľa typu parametrov `pub async fn` automaticky vstrekuje kontext runtime alebo dekóduje parametre z linky:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: vstrekne kontext požiadavky a rukoväti na zápis hlavičiek/Cookie do odpovede (vyhlásenie `SetCookie` alebo `SetHeader` automaticky nastaví `writes_head: true`)
- `@core.StreamTx[T]`: označí funkciu ako streamovací bod (`is_stream: true`) a zabalí streamovací odosielateľ
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: podľa potreby vstrekne asynchrónne extraktory a vytvorí na strane klienta zodpovedajúce väzby na overenie totožnosti alebo overovací kód
- Ostatné bežné parametre: spracujú sa ako vstupné parametre z linky a vytvorí sa pre ne príslušný dekódovateľ `icode`

### Popis generovaných súborov

- `<api>/<group>/*.icode.mbt`: vytvára enkódery/dekódery pre typy označené v zdrojovom kóde API ako `#icode._`
- `<gen>/func.mbt`: trvalo ukladá mapovanie konštánt `FUNC_<GROUP>_<FUNC>` a historické komentáre so zástupnými značkami `// removed: ...`
- `<gen>/<group>.mbt` a `<gen>/<group>.icode.mbt`: implementácie `RpcHandler`, konštruktor služby a dekódovač viacerých parametrov pre každú skupinu
- `<gen>/mount.mbt` a `<gen>/moon.pkg`: funkcia `mount` na jednorazové namontovanie všetkých ciest `PUT /<group>` a zoznam závislostí balíka
- `<js>/<Group>.hix/api.js` a `api.d.ts`: výstupné rozhrania na enkódovanie/dekódovanie `icode` a výzvy na strane klienta, rozdelené podľa skupín
