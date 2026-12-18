# demo/native

Point d'entrée du backend HTTP natif de l'application d'exemple, fournissant le routage des interfaces RPC binaires, les points de terminaison de captcha et la prise en charge des paramètres d'exploitation du processus natif (sans hébergement de fichiers statiques).

Lors de son démarrage, le service appelle [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) pour enregistrer un hook de détection, permettant ainsi d'exécuter dans l'environnement natif la même logique de détection de basculement pour PostgreSQL et Valkey que celle de [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Pour le débogage conjoint du front-end (par ex. `Captcha.hix`), exécutez `bun dev` dans `~/rs/any/webc`, en complément de ce service backend écoutant par défaut sur le port `18762`.

## Options de configuration

Contrôle de l'adresse d'écoute et de la cible de connexion du backend via des variables d'environnement :

- `HOST` et `PORT` : hôte et port d'écoute, par défaut `127.0.0.1` et `18762`

- `PG_URL` et `VK_URL` : chaînes de connexion optionnelles pour PostgreSQL / Valkey, prenant en charge plusieurs adresses de nœuds pairs séparées par des virgules

- `REUSE_PORT` et `PIN_CPU` : commutateur de réutilisation de port et numéro de cœur CPU à lequel le processus est lié

- `CTRL_UDS` et `READY_FILE` : chemin du socket de contrôle et fichier de notification du port prêt, utilisés par les scripts de test pour attendre synchroniquement le démarrage du service

## Compilation et tests

```sh
# Compiler et démarrer le backend natif (écoute par défaut sur http://127.0.0.1:18762)
moon run --target native demo/native

# Exécuter les tests de bout en bout couvrant demo/native et demo/cf
bun test ./demo/test.js
```
