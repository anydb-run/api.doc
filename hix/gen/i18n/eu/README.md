# hix/gen

`hix` RPC kode-sortagailua: zerbitzariko APIren iturri-kodetik automatikoki sortzen du MoonBit-eko bidegune-banaketa-kodea eta aurrealdeko JS/TS deialdi-estalkiak.

Zehaztutako direktorioan dauden MoonBit-eko `pub async fn` interfazeak eta `#icode._` datu-tipak eskaneatzen ditu; funtzioen zenbakizko ID egonkorrak automatikoki esleitzen ditu iraunkortasunez gordetzen (ezabatutako funtzioen leku-markak mantenduz), eta aldi berean `icode` kodetzaile-deskodetzaileak, zerbitzariko `RpcHandler` egokigailuak eta aurrealdeko tipo-deklarazioak sortzen ditu.

Zerbitzariko exekuzio-denborakoa [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) helbidean ikus daiteke; protokoloaren definizioa, berriz, [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Exekuzio-modua

Tresna hori Native helbururako bakarrik konpilatzen eta exekutatzen da; komando-lerroko parametroen bidez zehazten dira eskaneatzeko direktorioa eta irteera-bidea:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Komando-lerroko parametro ohikoen azalpenak:

- `--api <dir>`: eskaneatuko den API taldearen erro-direktorioa; lehenetsia `api` da
- `--gen <dir>`: sortutako MoonBit banaketa-kodearen irteera-direktorioa; lehenetsia `gen` da
- `--js <dir>`: sortutako JS eta `.d.ts` bezero-kodearen direktorioa; lehenetsia `web/ui` da
- `--pkg-prefix <mod/path>`: API taldearen paketearen moduluko prefijo osoa (nahitaezkoa; adibidez, `anydb/api/demo/app/api`)
- `--write-pkg`: `<gen>/moon.pkg` fitxategia beharrez gainidaztea (lehenetsiz, fitxategia existitzen ez denean bakarrik sortzen da)
- `-h` / `--help`: komando-lerroaren erabilera-argibideak inprimatzea

## Eskaneatzearen konbentzioak eta sortutako emaitzak

### Identifikatzen diren parametroen eginkizunak

Sortzaileak, `pub async fn` funtzioen parametroen tipoen arabera, exekuzio-denborako testuingurua automatikoki injektatzen du edo sareko parametroak deskodetzen ditu:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: eskaeraren testuingurua eta erantzuneko cabecera/Cookie idazketa-eragileak injektatzen ditu (`SetCookie` edo `SetHeader` deklaratu denean, automatikoki `writes_head: true` markatzen da)
- `@core.StreamTx[T]`: funtzioa fluxu-bidegune gisa markatzen du (`is_stream: true`) eta fluxu-bidaltzailea ontzen du
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: behar den moduan, erauzketa asinkronoak injektatzen ditu eta aurrealdeko autentifikazio- edo egiaztapen-kodearen loturak sortzen ditu
- Gainerako parametro arruntak: sareko sarrerako parametro gisa tratatzen dira eta dagokion `icode` deskodetzailea sortzen da

### Sortutako fitxategien azalpenak

- `<api>/<group>/*.icode.mbt`: APIren iturri-kodean `#icode._` markatutako tipoen kodetzaile-deskodetzaileak sortzen ditu
- `<gen>/func.mbt`: `FUNC_<GROUP>_<FUNC>` konstanteen mapak iraunkortasunez gordetzen ditu, baita `// removed: ...` lehenagoko leku-marken iruzkinak ere
- `<gen>/<group>.mbt` eta `<gen>/<group>.icode.mbt`: talde bakoitzeko `RpcHandler` inplementazioak, zerbitzu-eraikitzaileak eta parametro anitzeko deskodetzaileak
- `<gen>/mount.mbt` eta `<gen>/moon.pkg`: `PUT /<group>` bidegune guztiak modu bakarrean muntatzeko `mount` funtzioa eta paketearen mendekotasunen zerrenda
- `<js>/<Group>.hix/api.js` eta `api.d.ts`: talde bakoitzeko aurrealdeko `icode` kodetzaile-deskodetzaileak eta deialdi-interfazeak
