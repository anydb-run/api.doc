# icode/bench

Suite de tests de référence de sérialisation MoonBit, comparant les performances et l'encombrement de `icode`, `moonbitlang/protobuf` et de la bibliothèque standard `@json` sur un même lot de jeux de données.

## Jeux de données de test

- `log` : 10 000 entrées de journal d'accès structurées
- `mesh` : 25 000 maillages de sommets triangulaires 3D
- `minecraft_savedata` : 500 sauvegardes de joueur profondément imbriquées
- `mk48` : 1 000 frames de mise à jour temps réel d'entités et de terrain

## Exécution de l'évaluation

Exécuter les tests de référence en mode release sous Native et sous Wasm-GC respectivement :

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Exécuter toutes les vérifications aller-retour de codage/décodage ainsi que les tests de fumée `@bench` :

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Analyse de performance et génération de graphiques

Collecter des échantillons de points chauds du Time Profiler natif (macOS `xctrace`) :

```bash
moon run --release --target native --profile icode/bench
```

Exporter le code intermédiaire textuel Wasm-GC (WAT) pour analyser l'inlinage et les vérifications de limites :

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Aperçu local ou téléversement des graphiques SVG comparant les trois bibliothèques, puis mise à jour du document d'évaluation :

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
