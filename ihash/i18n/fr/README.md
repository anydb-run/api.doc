# ihash

Bibliothèque de hachage, XOF et flux de clés sautables de haute vitesse, fondée sur les fonctions de ronde AES et le pliage arborescent SIMD multicouche, dont le comportement est aligné sur le protocole Rust [ihash](https://github.com/u220/ihash) et dont les sorties sont identiques bit à bit sur l'ensemble des cibles backend.

Les cibles natives exploitent l'AES Crypto d'ARMv8 et l'AVX-512 VAES / AES-NI de x86_64 (distribution au moment de l'exécution, repli scalable compatible avec les processeurs dépourvus d'instructions matérielles) ; les cibles Wasm activent l'AES VPERM SIMD128, et les cibles Wasm-GC et JS exécutent un AES T-Table sans allocation de tas, offrant des résumés de plusieurs largeurs, un hachage incrémental via `Hasher` et un lecteur de flux de clés `Stream` prenant en charge `seek` / `fork`.

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/ihash",
}
```

Calculer des résumés de plusieurs largeurs, effectuer des écritures incrémentales et dériver un flux de clés déterministe :

```moonbit
// Calculer en une seule fois des résumés de 64 et 256 bits
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Écriture incrémentale en flux de scalaires variés et de tranches d'octets
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Créer un flux de clés permettant le positionnement aléatoire (seek) et la bifurcation (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Description des interfaces

### Calcul de résumés

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)` : acceptent un `BytesView` sans copie et un `seed` optionnel, et calculent des résumés little-endian de différentes largeurs
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)` : interfaces de résumé sans copie destinées à `FixedArray[Byte]`

### Écriture incrémentale et flux de clés

- `Hasher` : `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream` : `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Évaluation des performances

${ ./bench.md }

Le code source d'évaluation et les scripts de traçage se trouvent dans [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
