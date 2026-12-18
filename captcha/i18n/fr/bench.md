Sur la base d'Apple M2 Max (ARM64) et d'AMD Ryzen AI Max+ 395 (x86_64), comparaison, à taille de canevas par défaut, des débits de génération, de rendu et de vérification de `@captcha` (C natif/SIMD et Wasm-GC) ainsi que de Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) :

![Comparaison des débits entre MoonBit captcha et Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Le processus de génération complet mesure séparément le temps de rendu des particules et d'encodage WebP dynamique ; le backend natif active les phases de particules sous forme de tableaux de structures, le dessin de l'éclairage global NEON / AVX2 ainsi que l'antialiasing sans branche des taches lumineuses
- La déduction des coordonnées d'indice (`targets`) et la vérification des clics (`verify`) ne concernent que le calcul d'état de BLAKE3 et WyRand, sans nécessiter d'encodage ni de décodage du tampon de pixels
- Wasm-GC et le backend natif produisent, avec la même configuration, la même valeur de sel et la même graine, des positions de correspondance identiques coordonnée par coordonnée
