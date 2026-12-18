# demo/cf

Ejemplo de backend basado en [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) que ejecuta interfaces de RPC binario y CAPTCHA en Cloudflare Workers Wasm-GC, y que detecta nodos de PostgreSQL y Valkey mediante `cloudflare:sockets` (sin alojar archivos estáticos).

Las solicitudes dinámicas entran en las corrutinas de MoonBit a través de un puente de devolución de llamada no JSPI, lo que permite un enrutamiento de negocio y una conmutación por error entre múltiples nodos idénticos a los de la entrada nativa.

Para la depuración conjunta del frontend (por ejemplo, `Captcha.hix`), ejecute `bun dev` en `~/rs/any/webc` y utilícelo junto con `bun demo/cf/dev.js`, que escucha por defecto en el puerto `18762`.

## Arquitectura y reutilización

- Biblioteca de adaptación de sondas multiobjetivo [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): encapsula el análisis de `PG_URL` y `VK_URL` y la lógica de detección multi-nodo, para ser compartida por este ejemplo y [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Adhesivo del punto de entrada [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): durante la inicialización del módulo registra `@cf_sock.init_cf_sockets()`, `@demo_db.register()` y la fábrica de enrutamiento, y exporta al host `cf_on` e `http_start`
- Entrada del puente de sockets [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): monta `cloudflare:sockets` sobre un puente HTTP puro, y [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) reenvía directamente las solicitudes a la capa del puente
- Scripts comunes y herramientas de prueba: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) se encarga de la codificación y decodificación de tramas binarias y del análisis de identificadores de funciones; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) ensambla el directorio de ejecución de `workerd`; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) proporciona servicios simulados localmente

## Optimización de rendimiento y tamaño

- Instrucciones SIMD128 incrustadas: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) activa [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) para los objetivos `wasm` y `wasm-gc`, acelerando la extracción de bytes en búferes mediante instrucciones vectoriales `@simd`
- Preajustes de optimización unificados: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) y [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) mantienen el conjunto de características compatibles con Cloudflare Workers, y son activados por defecto por [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) y [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Equilibrio entre recorte en producción y depuración: la compilación de Release activa `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` y `--strip-*` para eliminar secciones de depuración; la compilación de Debug utiliza `-O1 -g` para conservar los símbolos de depuración, y los scripts permiten sobrescribir el nivel de optimización con `--opt`
- Optimización de cadenas en enlazado: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) activa `use-js-builtin-string` e `imported-string-constants` y, junto con `wasm_esm_integration_builtins`, reduce el tamaño del puente de cadenas

## Configuración

- Nombre del Worker objetivo: exporte `CF_NAME` en el archivo local `demo/cf/conf/cf/CF.js` o sobrescríbalos mediante la variable de entorno `CF_WORKER_NAME`; si no se configura, se utilizará [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) como valor predeterminado
- Credenciales de la interfaz: exporte `CF_TOKEN` y `CF_ID` en `~/.config/token/cf.js`
- Detección de bases de datos y caché: establezca `PG_URL` y `VK_URL` en `demo/cf/conf/cf/env.js` o mediante variables de entorno; para múltiples nodos equivalentes, sepárelos con comas en inglés. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) los reconocerá como `secret_text` y los subirá para su vinculación

```sh
# Ejemplo de cadena de conexión para múltiples nodos
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Ejecución y despliegue

```sh
# Ejecuta las pruebas de extremo a extremo que cubren demo/native y demo/cf (verifica SIMD128, RPC, CAPTCHA y conmutación por error)
bun test ./demo/test.js

# Inicia el servicio de desarrollo local de workerd (escucha por defecto en http://127.0.0.1:18762)
bun demo/cf/dev.js

# Compilar los artefactos con los niveles de optimización Debug y Release, respectivamente
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Empaquetar y optimizar, subir y desplegar en Cloudflare Workers y ejecutar las verificaciones en producción
bun demo/cf/dist.js
```
