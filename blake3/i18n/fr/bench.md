En se basant sur Apple M2 Max (ARM64 / ARMv8 NEON) et AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), comparaison du débit de `@blake3`, de la bibliothèque Rust officielle `blake3` et de [b3_tree](https://github.com/u220/b3_tree) en entrée continue, en sous-arbres par blocs (`hash_blocks`) et en fusion de nœuds parents (`merge_root`) :

![Comparaison du débit entre MoonBit blake3, Rust blake3 et b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Messages courts (de `hash_64b` à `hash_1k`) : compression directe via le chemin registre scalaire sur un seul bloc, évitant les latences de planification et de chargement SIMD
- Plusieurs blocs et messages volumineux (de `hash_16k` à `hash_4m`) : la cible Native distribue à l'exécution, selon les capacités du processeur, les noyaux de compression parallèle multi-blocs ARMv8 NEON ou x86 AVX2 / AVX-512
- `hash_blocks_4m` et `merge_root` : évaluation du débit du découpage des sous-arbres Merkle en tailles fixes et de la fusion incrémentielle des résumés de racine, avec une sortie cohérente au niveau octet par octet avec la spécification de `b3_tree`
- La cible Wasm-GC exécute le chemin registre scalaire, conciliant portabilité multiplateforme et cohérence des sorties
