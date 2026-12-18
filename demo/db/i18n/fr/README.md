# demo/db

Bibliothèque d'adaptation pour la détection de bases de données et de caches ciblée sur `native`, `wasm` et `wasm-gc`, destinée à éliminer le code de connexion redondant entre les services locaux en ligne de commande et les points d'entrée des fonctions en périphérie.

Elle enregistre l'établissement de connexion et la détection des pairs pour PostgreSQL et Valkey dans [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), permettant au paquetage métier principal de rester sans aucune dépendance à un client de base de données.

## Utilisation et interface

Après l'avoir importée dans `moon.pkg` du paquetage d'entrée de l'hôte, il suffit de l'enregistrer une seule fois lors du démarrage du service :

```moonbit
// Enregistrer les hooks de détection de la base de données et du cache lors de l'initialisation du service
@demo_db.register()

// Il est également possible de transmettre directement une chaîne de connexion (plusieurs adresses de pairs séparées par des virgules sont prises en charge) pour effectuer la détection
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

La convention de valeur retournée par l'interface est la suivante :

- Si l'entrée est vide ou ne contient que des éléments blancs, `"skipped"` est renvoyé

- Tous les pairs sont analysés successivement et `@pg.PeerClient::connect` (exécutant `SELECT version()`) ou `@vk.PeerClient::connect` (exécutant `@vk.ping`) est appelé ; si le premier pair n'est pas joignable, le passage automatique au pair suivant s'effectue

- En cas de succès, `"ok: <texte renvoyé par le serveur>"` est retourné ; en cas d'échec, `"err: <message d'erreur>"` est renvoyé

Les autres paramètres de connexion (tels que TLS, délais d'attente et authentification) sont hérités des analyseurs d'URI de [pg](https://atomgit.com/anydb/api/tree/main/pg) et [vk](https://atomgit.com/anydb/api/tree/main/vk).
