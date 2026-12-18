# hix/bench

Kit de micro-benchmarks et de tests de performance de bout en bout pour l'ordonnancement du framework RPC `hix`, couvrant le codage/décodage du protocole de ligne, l'encodage des cookies et la distribution des requêtes concurrentes côté serveur, avec comparaison à l'implémentation de référence Rust native `hix`.

Les composants principaux se trouvent dans [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) et [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Mode d'exécution

Exécuter les benchmarks en mode release sous Native ou Wasm-GC :

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Exécuter l'ensemble des benchmarks sous Native, Wasm-GC et le groupe témoin Rust, puis afficher le résumé :

```bash
bun ./hix/bench/script/run.js
```

## Éléments évalués

- `frame_encode_16` / `frame_encode_into_16` : encodage indépendant des trames de réponse en lot et encodage avec réutilisation du tampon
- `frame_decode_16` / `frame_decode_view_16` : décodage complet des trames de réponse en lot et parcours par vue sans copie
- `call_li_roundtrip_8` : aller-retour de codage/décodage de l'`icode` des requêtes groupées `CallLi` et validation des paramètres
- `b64url_roundtrip_64` : débit de codage/décodage base64url des cookies d'appareil
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16` : ordonnancement de bout en bout pour un appel unaire unique, des appels groupés concurrents et des flux poussés côté serveur
- `cookie_i_existing` : temps de chaîne RPC complète avec le middleware `CookieI` monté et un cookie d'appareil valide
