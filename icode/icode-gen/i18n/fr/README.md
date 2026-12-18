# icode-gen

L'outil en ligne de commande de génération de code statique de `anydb/icode` analyse les attributs externes `#icode.*` à l'aide de la grammaire officielle de `moonbitlang/parser` et génère du code de codage-décodage sans réflexion.

## Installation

```bash
moon install anydb/icode/icode-gen
```

Par défaut, l'installation se fait dans `~/.moon/bin/icode-gen`.

## Utilisation en ligne de commande

Exécutez dans le répertoire racine du projet ou dans un répertoire spécifié :

```bash
# Analyse le répertoire courant et génère ou met à jour les fichiers *.icode.mbt
icode-gen

# Analyse uniquement le package ou le fichier spécifié
icode-gen src/model.mbt lib/

# Vérifie si les fichiers générés sont à jour (adapté à l'IC ; renvoie un code de sortie non nul en cas d'obsolescence)
icode-gen --check
```

## Configuration et annotations

Configurer `moon.pkg` dans le répertoire du package utilisant `#icode.*` (les attributs d'outils externes en deux parties n'engendrent naturellement aucun avertissement, inutile de masquer des alertes du compilateur) :

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` lit automatiquement l'alias `@` (par défaut `@icode` ; si `"anydb/icode/lib"` est importé directement sans alias, `@lib` est utilisé) dans le fichier `moon.pkg` du répertoire du package.

Annotations prises en charge pour les types et les champs :

- `#icode._` : génère simultanément l'encodeur et le décodeur
- `#icode.encode` / `#icode.decode` : génère uniquement la logique de codage ou de décodage (annotations utilisables séparément ou combinées)
- `#icode.default` (appliqué à une structure ou à un champ final) : autorise le remplissage des champs finals manquants via `Default::default()` lors du décodage de données anciennes
- `#icode.default(expr)` (appliqué à un champ) : initialise les champs manquants avec une expression par défaut personnalisée
- `#icode.skip` : omet la sérialisation et la désérialisation de ce champ

## Règles d'analyse des répertoires

`icode-gen` ne traite que les fichiers sources `.mbt` ordinaires et ignore les fichiers `*.icode.mbt`, `*_test.mbt` et `*_wbtest.mbt`. Lors de l'analyse, il omet automatiquement les répertoires de build, de dépendances et cachés suivants, sans suivre les liens symboliques afin d'éviter les erreurs liées à des liens orphelins :

- Tous les répertoires commençant par `.` (comme `.git`, `.mooncakes`, `.repos`, `.agents`)
- Les répertoires `_build`, `target`, `node_modules`, `doc`, `_tmpl` ainsi que les répertoires de symboles de débogage `*.dSYM`
