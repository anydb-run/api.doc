# demo/app/gen

Paquet de liaison généré automatiquement par [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) pour la distribution des routes RPC et le codage-décodage des paramètres de l'application d'exemple. Ne pas modifier manuellement.

Regroupe toutes les fonctions asynchrones publiques de [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) et [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), et fournit des constantes stables d'ID de fonction numériques, des adaptateurs de points de terminaison serveur et des fonctions de montage en un clic.

## Régénérer

Après modification des définitions d'interface sous `demo/app/api`, exécutez le générateur de code pour actualiser ce paquet et les déclarations front-end :

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Interfaces exportées

- `mount(router, cfg?)` : monte les routes `PUT /todo` et `PUT /probe` sur `@srv.Router` et renvoie le routeur
- `todo_service(cfg?)` / `probe_service(cfg?)` : construit respectivement les instances `@core.RpcService` des groupes correspondants
- `TodoHandler` / `ProbeHandler` : types de répartiteurs statiques implémentant `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS` : constantes `UInt32` d'ID de fonction correspondant à chaque procédure distante
