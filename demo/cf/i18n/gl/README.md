# demo/cf

Exemplo de backend baseado en [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) que executa RPC binario e interfaces de códigos de verificación en Cloudflare Workers Wasm-GC, e descubre nodos de PostgreSQL e Valkey mediante `cloudflare:sockets` (sen aloxar ficheiros estáticos).

As solicitudes dinámicas entran nas corutinas de MoonBit a través dunha ponte de devolución de chamada non JSPI, logrando un enrutamento de negocio e unha conmutación por fallo entre múltiples nodos, equivalentes á entrada nativa.

Para a depuración conxunta do frontend (p. ex. `Captcha.hix`), execute `bun dev` en `~/rs/any/webc`, en combinación con `bun demo/cf/dev.js`, que escoita por defecto no porto `18762`.

## Arquitectura e reutilización

- Biblioteca de adaptación de sondas multiobxectivo [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): encapsula a análise de `PG_URL` e `VK_URL`, así como a lóxica de detección multi-nodo, para ser empregada conxuntamente por este exemplo e [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Pegamento de entrada [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): durante a inicialización do módulo rexistra `@cf_sock.init_cf_sockets()`, `@demo_db.register()` e a fábrica de enrutamento, e exporta ao anfitrión `cf_on` e `http_start`
- Punto de entrada da ponte de sockets [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): monta `cloudflare:sockets` sobre unha ponte HTTP pura, e [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) reenvía directamente as solicitudes á capa da ponte
- Scripts comúns e ferramentas de proba: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) encárgase da codificación e decodificación de fotogramas binarios e da análise de identificadores de funcións, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) constrúe o directorio de execución de `workerd`, e [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) proporciona servizos simulados localmente

## Optimización do rendemento e do tamaño

- Instrucións SIMD128 incorporadas: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) activa [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) nos obxectivos `wasm` e `wasm-gc` e acelera a extracción de bytes dos búferes mediante instrucións vectoriais `@simd`
- Preaxustes de optimización unificados: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) e [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) manteñen o conxunto de funcionalidades compatibles con Cloudflare Workers, e actívanse por defecto mediante [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) e [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Equilibrio entre recorte en publicación e depuración: a compilación Release activa `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` e `--strip-*` para eliminar as seccións de depuración; a compilación Debug emprega `-O1 -g` para conservar os símbolos de depuración, e os scripts permiten sobrescribir o nivel de optimización con `--opt`
- Optimización de cadeas durante a ligazón: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) activa `use-js-builtin-string` e `imported-string-constants` e, xunto con `wasm_esm_integration_builtins`, reduce o tamaño da ponte de cadeas

## Descrición da configuración

- Nome do Worker de destino: exporte `CF_NAME` no ficheiro local `demo/cf/conf/cf/CF.js` ou sobreescribao mediante a variable de contorna `CF_WORKER_NAME`; se non se configura, recáese en [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Credenciais da interface: exporte `CF_TOKEN` e `CF_ID` en `~/.config/token/cf.js`
- Detección de bases de datos e caché: configure `PG_URL` e `VK_URL` en `demo/cf/conf/cf/env.js` ou mediante variables de contorno; para varios nodos equivalentes, sepáreos por comas en inglés; [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) recoñecerá estes valores como `secret_text` e fará a súa carga vinculada

```sh
# Exemplo de cadea de conexión para varios nodos
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Execución e despregamento

```sh
# Executa as probas de extremo a extremo que cubren demo/native e demo/cf (comproba SIMD128, RPC, códigos de verificación e conmutación por fallo)
bun test ./demo/test.js

# Inicia o servizo de desenvolvemento local de workerd (escoita por defecto en http://127.0.0.1:18762)
bun demo/cf/dev.js

# Compilar os produtos con optimización Debug e Release, respectivamente
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Empaquetar, optimizar, cargar e despregar en Cloudflare Workers, e executar as comprobacións en produción
bun demo/cf/dist.js
```
