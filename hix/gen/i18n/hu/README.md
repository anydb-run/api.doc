# hix/gen

`hix` RPC-kódgenerátor, amely a szerveroldali API-forráskódból automatikusan létrehozza a MoonBit útvonal-elosztási kódját és a front-end JS/TS hívócsontvázait.

Beolvassa a megadott könyvtárban található MoonBit `pub async fn` interfészeket és `#icode._` adattípusokat, automatikusan kiosztja és tartósan elmenti a stabil numerikus függvényazonosítókat (a törölt függvények helyőrzőit is megőrizve), továbbá előállítja az `icode` kódoló- és dekódolóprogramját, a szerveroldali `RpcHandler` adaptert, valamint a front-end típusdeklarációkat.

A szerveroldali futásidei keretért lásd: [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), a protokolldefiníciókért lásd: [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Használat

A eszköz kizárólag Native célplatformon építhető és futtatható; a beolvasandó könyvtárat és a kimeneti útvonalat parancssori paraméterekkel adjuk meg:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

A leggyakrabban használt parancssori paraméterek:

- `--api <dir>`: a beolvasandó API-csoportok gyökérkönyvtára, alapértelmezett: `api`
- `--gen <dir>`: a létrehozott MoonBit elosztási kód kimeneti könyvtára, alapértelmezett: `gen`
- `--js <dir>`: a létrehozott JS- és `.d.ts`-klienskód könyvtára, alapértelmezett: `web/ui`
- `--pkg-prefix <mod/path>`: az API-csoport csomagjának teljes modul-előtagja (kötelező, pl. `anydb/api/demo/app/api`)
- `--write-pkg`: kényszeres felülírja a `<gen>/moon.pkg` fájlt (alapértelmezés szerint csak akkor hozza létre, ha nem létezik)
- `-h` / `--help`: a parancssori használati útmutató kiírása

## Beolvasási konvenciók és kimeneti fájlok

### Felismert paraméterek szerepei

A generátor a `pub async fn` függvények paramétertípusai alapján automatikusan beszúrja a futásidei kontextust, illetve dekódolja a hálózati paramétereket:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: beszúrja a kérés kontextusát, valamint a válasz fejlécének/Cookie-nak a beállítására szolgáló kezelőket (`SetCookie` vagy `SetHeader` deklarációja esetén automatikusan beállítja a `writes_head: true` jelzőt)
- `@core.StreamTx[T]`: a függvényt streamvégpontként jelöli (`is_stream: true`), és becsomagolja a streamküldőt
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: szükség szerint aszinkron extraktorokat szúr be, és létrehozza a front-end megfelelő hitelesítési vagy captcha-kötéseit
- Egyéb hagyományos paraméterek: a hálózati bemeneti paraméterekként kezelhetők, és a hozzájuk tartozó `icode` dekódolók generálódnak belőlük

### A létrehozott fájlok ismertetője

- `<api>/<group>/*.icode.mbt`: az API-forráskódban `#icode._` jelöléssel ellátott típusokhoz kódoló- és dekódolóprogramokat hoz létre
- `<gen>/func.mbt`: tartósan elmenti a `FUNC_<GROUP>_<FUNC>` konstansleképezéseket, valamint a `// removed: ...` formátumú, törölt függvények helyőrző megjegyzéseit
- `<gen>/<group>.mbt` és `<gen>/<group>.icode.mbt`: az egyes csoportok `RpcHandler`-megvalósításait, szolgáltatás-konstruktőrét és többparaméteres dekódolóit tartalmazza
- `<gen>/mount.mbt` és `<gen>/moon.pkg`: az összes `PUT /<group>` útvonalat egyetlen művelettel felszerelő `mount` függvényt, valamint a csomagfüggőségek listáját tartalmazza
- `<js>/<Group>.hix/api.js` és `api.d.ts`: csoportonként kimenetként előállított front-end `icode` kódoló- és dekódolóprogramokat, valamint hívóinterfészeket tartalmaz
