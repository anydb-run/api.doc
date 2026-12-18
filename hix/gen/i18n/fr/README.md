# hix/gen

Générateur de code RPC `hix` : génère automatiquement le code de distribution des routes MoonBit et les stubs d'appel JS/TS côté frontend à partir du code source de l'API côté serveur.

Scanne les interfaces `pub async fn` et les types de données `#icode._` dans le répertoire spécifié, attribue et persiste automatiquement des ID de fonction numériques stables (en conservant les espaces réservés pour les fonctions supprimées), puis produit le codeur/décodeur `icode`, l'adaptateur `RpcHandler` côté serveur et les déclarations de types côté frontend.

Pour le runtime côté serveur, voir [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ; pour la définition du protocole, voir [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Mode d'exécution

Cet outil ne s'exécute qu'après compilation pour la cible Native. Spécifiez le répertoire à scanner et le chemin de sortie via les paramètres en ligne de commande :

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Description des paramètres en ligne de commande courants :

- `--api <dir>` : répertoire racine du groupe d'API à scanner, par défaut `api`
- `--gen <dir>` : répertoire de sortie du code de distribution MoonBit généré, par défaut `gen`
- `--js <dir>` : répertoire du code client JS et `.d.ts` généré, par défaut `web/ui`
- `--pkg-prefix <mod/path>` : préfixe complet du module pour le paquet du groupe d'API (obligatoire, par exemple `anydb/api/demo/app/api`)
- `--write-pkg` : écrase de force `<gen>/moon.pkg` (par défaut, le fichier n'est créé que s'il n'existe pas)
- `-h` / `--help` : affiche l'aide concernant l'utilisation en ligne de commande

## Conventions de scan et produits générés

### Rôles des paramètres reconnus

Le générateur injecte automatiquement le contexte d'exécution ou décode les paramètres en ligne en fonction des types des paramètres de `pub async fn` :

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader` : injecte le contexte de la requête ainsi que les descripteurs pour l'écriture des en-têtes/Cookie de la réponse (la déclaration de `SetCookie` ou `SetHeader` marque automatiquement `writes_head: true`)
- `@core.StreamTx[T]` : marque la fonction comme point de terminaison en flux (`is_stream: true`) et l'enveloppe avec un émetteur de flux
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp` : injecte des extracteurs asynchrones selon les besoins et génère les liaisons correspondantes côté frontend pour l'authentification ou le code de vérification
- Autres paramètres classiques : traités comme des entrées en ligne et génèrent le décodeur `icode` correspondant

### Description des fichiers générés

- `<api>/<group>/*.icode.mbt` : génère des codeurs/décodeurs pour les types marqués `#icode._` dans le code source de l'API
- `<gen>/func.mbt` : persiste la correspondance des constantes `FUNC_<GROUP>_<FUNC>` ainsi que les commentaires d'espace réservé historiques `// removed: ...`
- `<gen>/<group>.mbt` et `<gen>/<group>.icode.mbt` : implémentation de `RpcHandler`, constructeur de service et décodeur multi-paramètres pour chaque groupe
- `<gen>/mount.mbt` et `<gen>/moon.pkg` : fonction `mount` permettant de monter d'un seul coup toutes les routes `PUT /<group>`, ainsi que la liste des dépendances du paquet
- `<js>/<Group>.hix/api.js` et `api.d.ts` : code de codage/décodage `icode` et interfaces d'appel côté frontend, produits par groupe
