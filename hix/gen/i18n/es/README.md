# hix/gen

Generador de código RPC `hix`: a partir del código fuente de la API del servidor, genera automáticamente el código de distribución de rutas de MoonBit y los stubs de llamada en JS/TS para el frontend.

Escanea los métodos `pub async fn` de MoonBit y los tipos de datos `#icode._` en el directorio especificado; asigna y persiste automáticamente IDs numéricos estables de función (conservando marcadores de posición de funciones eliminadas) y genera codificadores/decodificadores `icode`, adaptadores `RpcHandler` para el servidor y declaraciones de tipos para el frontend.

El tiempo de ejecución del servidor se encuentra en [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); la definición del protocolo, en [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Modo de ejecución

Esta herramienta solo se compila y ejecuta para el objetivo Native; el directorio de escaneo y la ruta de salida se especifican mediante argumentos de línea de comandos:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Descripción de los argumentos de línea de comandos más habituales:

- `--api <dir>`: directorio raíz del grupo de API a escanear; por defecto, `api`
- `--gen <dir>`: directorio de salida del código de distribución de MoonBit generado; por defecto, `gen`
- `--js <dir>`: directorio del código cliente en JS y `.d.ts` generado; por defecto, `web/ui`
- `--pkg-prefix <mod/path>`: prefijo de módulo completo del paquete del grupo de API (obligatorio; p. ej. `anydb/api/demo/app/api`)
- `--write-pkg`: sobrescribe forzosamente `<gen>/moon.pkg` (por defecto, solo se crea si el archivo no existe)
- `-h` / `--help`: muestra la descripción del uso de la línea de comandos

## Convenciones de escaneo y artefactos generados

### Roles de los parámetros reconocidos

El generador, según el tipo de los parámetros de `pub async fn`, inyecta automáticamente el contexto de tiempo de ejecución o decodifica los parámetros en línea:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: inyecta el contexto de la solicitud y los manejadores para escribir encabezados/Cookie en la respuesta (al declarar `SetCookie` o `SetHeader`, se marca automáticamente `writes_head: true`)
- `@core.StreamTx[T]`: marca la función como endpoint de streaming (`is_stream: true`) y envuelve el emisor de streaming
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: inyecta extractores asíncronos según sea necesario y genera las correspondientes vinculaciones de autenticación o códigos de verificación en el frontend
- Resto de parámetros habituales: se procesan como parámetros de entrada en línea y se genera el decodificador `icode` correspondiente

### Descripción de los archivos generados

- `<api>/<group>/*.icode.mbt`: genera codificadores/decodificadores para los tipos marcados con `#icode._` en el código fuente de la API
- `<gen>/func.mbt`: persiste el mapeo de constantes `FUNC_<GROUP>_<FUNC>` y los comentarios históricos de marcadores de posición `// removed: ...`
- `<gen>/<group>.mbt` y `<gen>/<group>.icode.mbt`: implementaciones de `RpcHandler`, constructores de servicio y decodificadores de múltiples parámetros para cada grupo
- `<gen>/mount.mbt` y `<gen>/moon.pkg`: función `mount` que registra de una sola vez todas las rutas `PUT /<group>` y lista de dependencias del paquete
- `<js>/<Group>.hix/api.js` y `api.d.ts`: codificación/decodificación `icode` e interfaces de llamada del frontend, generadas por grupo
