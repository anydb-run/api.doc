# demo/app/gen

Paquete de conexión para la distribución de rutas RPC y la codificación/decodificación de parámetros, generado automáticamente por [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) para la aplicación de ejemplo. No lo edite manualmente.

Recopila todas las funciones asíncronas públicas de [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) y [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), proporcionando constantes estables de ID numérico de función, adaptadores de puntos finales del servidor y funciones de montaje con un solo clic.

## Regenerar

Tras modificar las definiciones de interfaz en `demo/app/api`, ejecute el generador de código para actualizar este paquete y las declaraciones del frontend:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Interfaces exportadas

- `mount(router, cfg?)`: monta las rutas `PUT /todo` y `PUT /probe` en `@srv.Router` y devuelve el enrutador
- `todo_service(cfg?)` / `probe_service(cfg?)`: construye las instancias de `@core.RpcService` de cada grupo correspondiente
- `TodoHandler` / `ProbeHandler`: tipos de distribuidores estáticos que implementan `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: constantes de ID de función de tipo `UInt32` para cada procedimiento remoto
