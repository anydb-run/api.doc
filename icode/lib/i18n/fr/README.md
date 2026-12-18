# icode/lib

Bibliothèque centrale de sérialisation et désérialisation binaire par colonnes pour MoonBit, conçue pour les cibles Native (LLVM) et Wasm-GC.

Les champs de même type sont regroupés et compressés par colonnes, alliant faible encombrement et haut débit, tout en conservant la compatibilité du protocole little-endian avec la version Rust de `icode`.

## Évaluation des performances

${ ./bench.md }

## Exemples d'installation et d'utilisation

Installer les dépendances et l'outil de génération de code :

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Dans `moon.pkg`, importez le temps d'exécution (`#icode.*` appartient à l'espace de noms des attributs d'outils externes de MoonBit, sans avertissement du compilateur) :

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Ajoutez la marque `#icode._` à une structure ou une énumération, exécutez `icode-gen` pour générer le code de (dé)sérialisation `*.icode.mbt`, puis appelez-le directement :

```moonbit
// Codage et décodage directs
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Réutilisation du tampon de sortie pour réduire les allocations mémoire
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Limite personnalisée de longueur de décodage (protection contre les entrées malveillantes ou malformées)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Interfaces principales

- `encode` : sérialise une valeur implémentant `Encode` en un flux d'octets déterministe au format little-endian
- `encode_with_out` : sérialise en réutilisant un tampon `Out`
- `decode` : décode une valeur implémentant `Decode` avec la limite par défaut ; en cas d'échec, lève `IcodeError`
- `decode_with_limit` : décode en utilisant une limite personnalisée pour la longueur des colonnes
- `Out::new` / `Out::clear` : crée et réinitialise un tampon d'encodage réutilisable
- `IcodeError` : énumération des erreurs de décodage (dépassement de limite, encodage malformé, échec de la validation UTF-8, clés dupliquées, etc.)
