Sur la base d'Apple M2 Max (ARM64 / ARMv8 Crypto) et d'AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), comparaison du débit de `@ihash`, de [ihash](https://github.com/u220/ihash) en Rust et de `@builtin.Hasher` de la bibliothèque standard MoonBit sur des messages de différentes tailles avec remplissage par flux clé CTR :

![Comparaison du débit entre ihash MoonBit, ihash Rust et la bibliothèque standard](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Plage des messages courts (de `hash_16b` à `hash_256b`) : évaluation des frais fixes liés à la convention d'appel, à la préparation de la trame de pile et à une passe de compression AES
- Plage des messages moyens et grands (de `hash_1k` à `hash_1m`) : la cible Native exploite un pipeline matériel multicanal pour compresser les blocs d'entrée en parallèle, atteignant la limite de bande passante de l'accès mémoire et du décodage
- `stream_1m` : évaluation du débit de sortie de `Stream::fill` lors de la génération par lots du flux clé AES-CTR via des instructions matérielles
- La cible Wasm-GC exécute une implémentation AES T-Table sans allocation sur le tas, garantissant une cohérence bit à bit avec les implémentations de référence Native et Rust
