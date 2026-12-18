# anydb/icode

Bibliothèque MoonBit de sérialisation et désérialisation binaires en format colonne, ciblée simultanément sur les backends Native (LLVM) et Wasm-GC, assurant une interopérabilité byte à byte du protocole filaire little-endian avec la version Rust `icode` et la version JS `@i18n.site/icode`.

Les champs de même type sont réorganisés par colonnes, combinant compression par bits, réparation des valeurs aberrantes par PFOR, dictionnaire de chaînes par segments et voies SIMD v128 / scalaires, pour concilier débit élevé et faible encombrement encodé.

## Installation et configuration

Ajoutez la dépendance d'exécution au projet et installez l'outil de génération de code en ligne de commande :

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Dans le répertoire du paquet nécessitant l'encodage/décodage, configurez `moon.pkg` (en utilisant l'espace de noms d'attributs d'outils externes MoonBit `#icode.*`, zéro avertissement du compilateur, aucune alerte à désactiver) :

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Démarrage rapide

Annoter la structure ou l'énumération avec `#icode._` (ou annoter `#icode.encode` / `#icode.decode` séparément) :

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Exécutez `icode-gen` pour générer le code d'encodage/décodage `*.icode.mbt` dans le même répertoire (utilisez `icode-gen --check` en mode de validation CI) :

```bash
icode-gen
icode-gen --check
```

Sérialisez ou désérialisez directement dans le code applicatif :

```moonbit
// Encodage et décodage directs
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Réutilisation du tampon de sortie pour réduire les allocations mémoire
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Limite de longueur de décodage personnalisée (protection contre les entrées malveillantes déformées)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Composition des modules

- `anydb/icode/lib` : temps d'exécution binaire en format colonne de base (`Encode`, `Decode`, `Out`, `IcodeError`, décodeurs de compression SIMD et scalaires)
- `anydb/icode/ast` : bibliothèque de parsing syntaxique et de génération de code `#icode.*` basée sur `moonbitlang/parser`
- `anydb/icode/icode-gen` : outil exécutable autonome de génération de code `icode-gen`, qui analyse le code source et génère `*.icode.mbt`

## Évaluations de performance

Basé sur les quatre groupes de référence `log`, `mesh`, `minecraft_savedata`, `mk48`, comparaison entre `moonbitlang/protobuf` officiel et `@json` sous Native (Apple M2 Max) et Wasm-GC (moonrun release) :

- Par rapport à `moonbitlang/protobuf` : le débit moyen géométrique de sérialisation sur les deux cibles augmente de 16,5x (Native 31,0x, Wasm-GC 8,8x), la désérialisation augmente de 10,8x (Native 8,9x, Wasm-GC 13,0x), la taille brute est réduite de 57,5 %
- Par rapport à `core/json` : le débit moyen géométrique de sérialisation sur les deux cibles augmente de 23,6x (Native 33,1x, Wasm-GC 16,8x), la désérialisation augmente de 28,8x (Native 26,7x, Wasm-GC 31,1x), la taille brute est réduite de 87,6 %

![Comparaison des débits de sérialisation et de désérialisation de MoonBit (Native et Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparaison des encombrements encodés MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
