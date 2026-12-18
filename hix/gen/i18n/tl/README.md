# hix/gen

Ang `hix` na RPC code generator — awtomatikong nagpapatupok ng MoonBit na routing dispatch code at frontend JS/TS na call stub mula sa source code ng server-side API.

Iini-scan ang mga MoonBit `pub async fn` interface at `#icode._` na data type sa tinukoy na directory; awtomatikong naglalaan at nagpapanatili ng matatag na numeric na function ID (pinapanatili ang placeholder ng mga binubura na function), at sabay nagpapatupok ng `icode` na encoder/decoder, server-side `RpcHandler` adapter, at frontend type declarations.

Tingnan ang [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) para sa server-side runtime; tingnan ang [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) para sa protocol definitions.

## Paraan ng Pagpapatakbo

Ang tool na ito ay tumatakbo lamang sa Native na target na build; tinutukoy ang scan directory at output path sa pamamagitan ng mga command-line argument:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Mga karaniwang command-line argument:

- `--api <dir>`: root directory ng API group na i-scan; default ay `api`
- `--gen <dir>`: output directory ng nabuong MoonBit na dispatch code; default ay `gen`
- `--js <dir>`: directory ng nabuong JS at `.d.ts` na client code; default ay `web/ui`
- `--pkg-prefix <mod/path>`: kumpletong module prefix ng API group na package (kinakailangan, halimbawa: `anydb/api/demo/app/api`)
- `--write-pkg`: piliting i-overwrite ang `<gen>/moon.pkg` (default: lilikha lamang kung wala pa ang file na ito)
- `-h` / `--help`: ipakita ang command-line usage na gabay

## Mga Pamantayan sa Pag-scan at mga Output

### Mga Kinikilalang Papel ng Parameter

Awtomatikong nag-i-inject ang generator ng runtime context o nagde-decode ng online parameters batay sa mga parameter type ng `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: nag-i-inject ng request context at response header/Cookie na write handle (kapag idineklara ang `SetCookie` o `SetHeader`, awtomatikong mamarkahan bilang `writes_head: true`)
- `@core.StreamTx[T]`: minamarkahan ang function bilang streaming endpoint (`is_stream: true`) at binabalot ang stream sender
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: nag-i-inject ng async extractor ayon sa pangangailangan at bumubuo ng kaukulang frontend binding para sa authentication o CAPTCHA
- Iba pang ordinaryong parameter: pinaproseso bilang online na input parameter at bumubuo ng kaukulang `icode` decoder

### Mga Detalye ng Nabuong File

- `<api>/<group>/*.icode.mbt`: bumubuo ng encoder/decoder para sa mga type na may markang `#icode._` sa source code ng API
- `<gen>/func.mbt`: pinapanatili ang `FUNC_<GROUP>_<FUNC>` na constant mapping at mga historical na placeholder comment na `// removed: ...`
- `<gen>/<group>.mbt` at `<gen>/<group>.icode.mbt`: `RpcHandler` implementation, service constructor, at multi-parameter decoder para sa bawat group
- `<gen>/mount.mbt` at `<gen>/moon.pkg`: `mount` function para i-mount ang lahat ng `PUT /<group>` routes sa isang tatanaw, kasama ang package na dependency list
- `<js>/<Group>.hix/api.js` at `api.d.ts`: frontend `icode` na encoder/decoder at call interface na inilalabas ayon sa group
