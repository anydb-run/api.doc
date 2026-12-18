# hix/gen

`hix` RPC code generator that automatically produces MoonBit route dispatch code and frontend JS/TS call stubs from server-side API source.

Scans a given directory for MoonBit `pub async fn` interfaces and `#icode._` data types, automatically assigns and persists stable numeric function IDs (preserving placeholders for removed functions), and emits `icode` codecs, server-side `RpcHandler` adapters, and frontend type declarations.

See [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) for the server-side runtime and [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) for protocol definitions.

## Usage

This tool is only available in Native target builds; specify the scan directory and output paths via command-line arguments:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Common command-line arguments:

- `--api <dir>`: Root directory of API groups to scan; defaults to `api`
- `--gen <dir>`: Output directory for generated MoonBit dispatch code; defaults to `gen`
- `--js <dir>`: Output directory for generated JS and `.d.ts` client code; defaults to `web/ui`
- `--pkg-prefix <mod/path>`: Full module prefix of the API group package (required, e.g. `anydb/api/demo/app/api`)
- `--write-pkg`: Force-overwrite `<gen>/moon.pkg` (by default the file is only created when it does not exist)
- `-h` / `--help`: Print command-line usage

## Scanning Conventions and Outputs

### Recognized Parameter Roles

The generator inspects the argument types of `pub async fn` and automatically injects runtime context or decodes wire parameters:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Injects the request context and response header/Cookie write handles (automatically sets `writes_head: true` when `SetCookie` or `SetHeader` is declared)
- `@core.StreamTx[T]`: Marks the function as a streaming endpoint (`is_stream: true`) and wraps the stream sender
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Injects async extractors on demand and generates the corresponding frontend auth or captcha bindings
- All remaining parameters: Treated as wire input arguments with corresponding `icode` decoders generated

### Generated Files

- `<api>/<group>/*.icode.mbt`: Codecs generated for types marked `#icode._` in the API source
- `<gen>/func.mbt`: Persistent `FUNC_<GROUP>_<FUNC>` constant mapping and `// removed: ...` historical placeholder comments
- `<gen>/<group>.mbt` and `<gen>/<group>.icode.mbt`: Per-group `RpcHandler` implementations, service constructors, and multi-argument decoders
- `<gen>/mount.mbt` and `<gen>/moon.pkg`: The `mount` function that registers all `PUT /<group>` routes in one call, plus the package dependency manifest
- `<js>/<Group>.hix/api.js` and `api.d.ts`: Per-group frontend `icode` codec and call interfaces
