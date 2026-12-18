# blake3

Bibliothèque de hachage cryptographique BLAKE3 et de vérification d'arbres de Merkle par blocs, dont l'interface et le comportement sont compatibles avec la spécification Rust [b3_tree](https://github.com/u220/b3_tree).

Prend en charge le hachage en une seule passe, les résumés incrémentiels en flux, les sorties extensibles de longueur arbitraire (XOF), l'authentification de message avec clé, la dérivation de clés par contexte, les rappels de sous-hachage par bloc et la fusion incrémentielle de blocs en flux (`Merger`). Pour les cibles Native, elle active les extensions C distribuées au moment de l'exécution avec ARMv8 NEON et x86_64 AVX-512F+BW / AVX2 ; pour les cibles Wasm, elle active la compression parallèle SIMD128 ; pour les cibles Wasm-GC et JS, elle exécute une implémentation scalaire sans allocation utilisant des registres.

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/blake3",
}
```

Calcul des résumés standards, des hachages avec clé et de la fusion incrémentielle par blocs :

```moonbit
// Hachage standard en une seule passe et hachage de tranches
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Authentification avec clé et dérivation de clés à partir d'un contexte
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Sortir le sous-hachage de chaque bloc en une seule passe, pour la reprise après interruption et la vérification par blocs
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Calculer indépendamment le sous-hachage d'un seul bloc à un décalage donné, puis fusionner dans l'ordre pour restaurer le hachage racine
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Hachage incrémentiel en flux, rappels de sous-hachage par bloc et fusion incrémentielle du hachage racine :

```moonbit
// Écriture en flux standard et sortie extensible (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Écrire en flux et déclencher les rappels de sous-hachage à chaque frontière de bloc
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Utiliser le fusionneur incrémentiel pour insérer les sous-hachages dans l'ordre et restaurer le hachage racine
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Documentation de l'interface

### Résumé de base et modes avec clé

- `empty_hash()` : renvoie le résumé BLAKE3 standard correspondant à une entrée vide
- `hash(data)` : calcule le résumé standard d'une `BytesView`
- `hash_xof(data, out_len)` : génère un résumé de sortie extensible de la longueur spécifiée en octets.
- `keyed_hash(key, data)` : calcule un BLAKE3-MAC à l'aide d'une clé
- `derive_key(context, key_material)` : dérive une clé à partir d'une chaîne de contexte de séparation de domaine
- `hash_uint64_block(m0, ..., m15, block_len)` : effectue une compression sans allocation sur un seul bloc chargé dans les registres de message et renvoie les 64 premiers bits en ordre little-endian

### Arbres de blocs et fusion parallèle

- `hash_with(data, on_block, block_size?)` : parcourt les blocs selon une taille puissance de deux, renvoie pour chaque bloc `(offset, block_len, sub_hash)` et renvoie le hachage racine
- `hash_blocks(data, block_size?)` : renvoie un tuple `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)` : calcule indépendamment le sous-hachage d'un bloc de données aligné sur `offset` (définir `is_only = true` si la longueur totale ne dépasse pas celle d'un bloc)
- `merge_root(hashes)` : fusionne en une seule fois les sous-hachages de blocs ordonnés pour restaurer le résumé racine
- `Merger` : `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — fusion incrémentielle de sous-hachages en flux

### Calcul incrémental en flux et constantes

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)` : construit différents types de hacheurs en flux
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()` : ajoute des données `BytesView` de manière incrémentielle, extrait le résumé ou réinitialise l'état
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE` : constantes de longueur standard
- `Blake3Error` : `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, avec une méthode `message()`

## Évaluation des performances

${ ./bench.md }

Le code source des évaluations et les scripts de tracé se trouvent dans [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
