# crc

Bibliothèque de contrôle de redondance cyclique entièrement implémentée en MoonBit, prenant en charge les cibles Native, Wasm-GC, Wasm et JS.

Intègre CRC16-XMODEM, CRC16-CCITT-FALSE, ainsi que CRC32 et CRC32C optimisés par table de recherche parallèle, et fournit un calculateur incrémental par flux et une interface de fusion de matrices GF(2).

## Exemples d'utilisation

Importez dans `moon.pkg` :

```moonbit
import {
  "anydb/api/crc",
}
```

Calcul unique ou calcul incrémental par blocs avec fusion des sommes de contrôle :

```moonbit
// Calcul unique de CRC16-XMODEM, CRC32 et CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Réutilisation après réinitialisation d'un calcul incrémental par blocs
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Fusion des sommes de contrôle de deux segments sans les données d'origine
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algorithmes et fonctionnalités

- Toutes les interfaces acceptent `BytesView` ; la lecture par fragments ne nécessite aucune copie
- CRC32 et CRC32C utilisent une boucle principale à table par tranches, traitant plusieurs octets à chaque itération pour améliorer le débit sur les gros ensembles de données
- `crc32_combine` et `crc32c_combine` reposent sur l'élévation rapide de matrices GF(2) pour fusionner les sommes de contrôle par segments en temps logarithmique

## Description des interfaces

### Contrôle à seize bits

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)` : calcule en une seule fois le CRC16-XMODEM d'une tranche d'octets ou d'une chaîne purement ASCII (valeur initiale nulle, adapté au hachage des emplacements de cluster)
- `crc16_ccitt(data)` : calcule en une seule fois le CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()` : construit un calculateur incrémental à utiliser avec `update(chunk)`, `finalize()`, `reset()`

### Contrôle à trente-deux bits

- `crc32(data)` / `crc32c(data)` : calcule en une seule fois les sommes de contrôle IEEE 802.3 et Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()` : construit un calculateur incrémental à utiliser avec `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)` : fusionne les sommes de contrôle de deux segments adjacents en la somme de contrôle des données concaténées

Le code source et les tests sont disponibles sur [crc](https://github.com/anydb-run/api/tree/main/crc).
