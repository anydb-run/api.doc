# demo/app/gen

Paquete de cola xerado automaticamente por [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) para a distribución de rutas RPC e a codificación/descodificación de parámetros da aplicación de exemplo; non o edites manualmente.

Resume todas as funcións asíncronas públicas de [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) e [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), proporcionando constantes estables de ID numérico de función, adaptadores de puntos finais do servidor e funcións de montaxe nun só clic.

## Rexerar

Tras modificar as definicións de interface baixo `demo/app/api`, executa o xerador de código para actualizar este paquete e as declaracións do frontend:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Exportar interfaces

- `mount(router, cfg?)`: monta as rutas `PUT /todo` e `PUT /probe` en `@srv.Router` e devolve o enrutador
- `todo_service(cfg?)` / `probe_service(cfg?)`: constrúe, respectivamente, as instancias de `@core.RpcService` dos grupos correspondentes
- `TodoHandler` / `ProbeHandler`: tipos de distribuidor estático que implementa `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: constantes de ID de función `UInt32` para cada procedemento remoto
