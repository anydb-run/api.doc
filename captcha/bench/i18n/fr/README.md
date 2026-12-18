# captcha/bench

Suite de référence de performance de bout en bout pour la génération de CAPTCHA par sélection de particules lumineuses, le rendu de particules, le codage d'animations WebP et la vérification par clic.

La bibliothèque principale se trouve dans [captcha](https://github.com/anydb-run/api/tree/main/captcha) ; les indicateurs de comparaison figurent dans la section d'évaluation des performances de la documentation de cette bibliothèque.

## Mode d'exécution

Exécuter les tests de référence de bout en bout pour Native et Wasm-GC :

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Exécuter les tests de comparaison de bout en bout pour MoonBit et Rust, puis générer les résultats :

```bash
bun ./captcha/bench/script/run.js
```

Analyser les fonctions critiques à l'aide d'outils d'échantillonnage et de désassemblage :

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Projets d'évaluation

- Génération complète du défi : temps total couvrant la planification de la mise en page, l'interpolation de la lumière du ciel, le rendu des particules et le codage d'animations WebP
- Rendu des particules uniquement : mesurer de manière isolée le temps de disposition des `targets` ainsi que la synthèse des particules et de l'arrière-plan par image
- Dérivation des cibles uniquement : évaluer le temps de dérivation des coordonnées par BLAKE3 et WyRand purs
- Vérification par clic : évaluer la consommation de stockage et le temps de vérification des impacts dans les zones circulaires
