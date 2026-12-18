# demo/app/gen

Pacote de cola para roteamento RPC e codificação/decodificação de parâmetros, gerado automaticamente pelo [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) para a aplicação de exemplo. Não edite manualmente.

Agrupa todas as funções assíncronas públicas em [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) e [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), fornecendo constantes de ID de função numérica estáveis, adaptadores de endpoint de servidor e funções de montagem em um clique.

## Regenerar

Após modificar as definições de interface em `demo/app/api`, execute o gerador de código para atualizar este pacote e as declarações do frontend:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Exportações

- `mount(router, cfg?)`: monta as rotas `PUT /todo` e `PUT /probe` no `@srv.Router` e retorna o roteador
- `todo_service(cfg?)` / `probe_service(cfg?)`: constroem, respectivamente, instâncias de `@core.RpcService` para os grupos correspondentes
- `TodoHandler` / `ProbeHandler`: tipos de distribuidor estático que implementam `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: constantes de ID de função `UInt32` para cada procedimento remoto
