# hix/gen

Generador de codi RPC `hix`: a partir del codi font de l'API del servidor, genera automàticament el codi de distribució de rutes de MoonBit i les esquelets de crida en JS/TS per al frontend.

Escaneja les interfícies MoonBit `pub async fn` i els tipus de dades `#icode._` del directori especificat, assigna i persisteix automàticament ID numèrics estables per a les funcions (conservant els marcadors d'espai de les funcions eliminades) i genera alhora codificadors/descodificadors `icode`, adaptadors `RpcHandler` per al servidor i declaracions de tipus per al frontend.

Per a l'entorn d'execució del servidor, vegeu [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); per a la definició del protocol, vegeu [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Com executar-lo

Aquesta eina només es compila i executa per a l'objectiu Native. Especifiqueu el directori d'escaneig i la ruta de sortida mitjançant paràmetres de línia d'ordres:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Descripció dels paràmetres de línia d'ordres més habituals:

- `--api <dir>`: directori arrel del grup d'APIs a escanejar; per defecte, `api`
- `--gen <dir>`: directori de sortida per al codi de distribució de MoonBit generat; per defecte, `gen`
- `--js <dir>`: directori per al codi client en JS i `.d.ts` generat; per defecte, `web/ui`
- `--pkg-prefix <mod/path>`: prefix complet del mòdul del paquet del grup d'APIs (obligatori; per exemple, `anydb/api/demo/app/api`)
- `--write-pkg`: sobreescriu forçosament `<gen>/moon.pkg` (per defecte, només el crea si no existeix)
- `-h` / `--help`: mostra les instruccions d'ús de la línia d'ordres

## Convencions d'escaneig i resultats

### Rols dels paràmetres reconeguts

El generador injecta automàticament el context d'execució o descodifica els paràmetres en línia segons el tipus dels paràmetres de `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: injecta el context de la sol·licitud i els manipuladors per escriure capçaleres/Cookies de resposta (declarar `SetCookie` o `SetHeader` marca automàticament `writes_head: true`)
- `@core.StreamTx[T]`: marca la funció com a punt final de flux (`is_stream: true`) i l'envolta amb un emissor de flux
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: injecta, segons calgui, extractors asíncrons i genera al frontend les vinculacions corresponents per a l'autenticació o els codis de verificació
- Resta de paràmetres habituals: es tracten com a entrades en línia i es genera el descodificador `icode` corresponent

### Descripció dels fitxers generats

- `<api>/<group>/*.icode.mbt`: genera codificadors/descodificadors per als tipus marcats amb `#icode._` al codi font de l'API
- `<gen>/func.mbt`: persisteix el mapatge de constants `FUNC_<GROUP>_<FUNC>` i els comentaris històrics de marcador d'espai `// removed: ...`
- `<gen>/<group>.mbt` i `<gen>/<group>.icode.mbt`: implementació de `RpcHandler`, constructors de servei i descodificadors de múltiples paràmetres per a cada grup
- `<gen>/mount.mbt` i `<gen>/moon.pkg`: funció `mount` que munta d'una sola vegada totes les rutes `PUT /<group>` i llista de dependències del paquet
- `<js>/<Group>.hix/api.js` i `api.d.ts`: interfaç de codificació/descodificació `icode` i de crida del frontend, generades per grup
