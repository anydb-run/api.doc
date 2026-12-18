# buf

Bibliothèque de tampons d'octets extensibles à copie nulle, de tampons de lecture glissants en flux et de lecture/écriture d'entiers en little-endian/big-endian, prenant en charge les cibles Native, Wasm-GC, Wasm et JS.

Repose sur `FixedArray[Byte]` comme stockage continu sous-jacent ; côté écriture, `ByteBuf` assure l'écriture inline d'entiers et le remplissage in-place, tandis que côté lecture, `ReadBuf` offre une fenêtre glissante à temps linéaire amorti et la recherche sans copie d'entiers, d'ASCII, d'UTF-8 et de délimiteurs de ligne, en réduisant sa taille pour libérer de la mémoire lorsqu'il retombe en inactivité.

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/buf",
}
```

Utiliser `ByteBuf` pour assembler des messages binaires et remplir la longueur, puis utiliser `ReadBuf` pour analyser les paquets de données en flux :

```moonbit
// Crée un tampon d'écriture selon la capacité indiquée, puis écrit séquentiellement l'identifiant, la longueur du placeholder et la charge utile
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Utilise un tampon de lecture glissant pour lire par incréments les champs et les délimiteurs de ligne
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Description des interfaces

### Tampon d'écriture

- `ByteBuf(capacity?)` : Crée un tampon d'écriture avec une capacité initiale optionnelle
- `length()` / `capacity()` / `is_empty()` / `raw_data()` : Renvoie le nombre d'octets écrits, la capacité sous-jacente et le `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)` : Réutilise le tampon, ajuste sa longueur ou réduit sa taille en période d'inactivité
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64` : Ajoute un octet, un fragment de tableau de taille fixe, un `BytesView`, du texte UTF-8 et un entier décimal sans allocation
- `utf8_byte_length(text)` : Calcule sans allocation la longueur UTF-8 en octets identique à celle de `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le` : Ajout d'entiers little-endian et remplissage in-place
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be` : Ajout d'entiers big-endian et remplissage in-place
- `view()` / `to_bytes()` : Renvoie un `BytesView` sans copie sur la plage écrite ou exporte un `Bytes` immuable

### Tampon de lecture glissant

- `ReadBuf(warm_capacity?, max_idle_capacity?)` : Crée un tampon de lecture en flux avec une capacité persistante et un plafond de récupération en inactivité
- `push(chunk)` / `consume(n)` / `clear()` : Ajoute des fragments, avance la fenêtre de consommation et, lorsque la limite est dépassée et que la consommation revient à zéro, réduit la taille pour revenir à la capacité persistante
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()` : Interroge la fenêtre non lue, permet la lecture par indice, les tranches de vue sans copie et l'extraction d'octets
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le` : Lecture d'entiers big-endian et little-endian sans copie
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)` : Analyse sans allocation d'entiers ASCII décimaux signés basée sur SWAR, avec vérification de dépassement
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)` : Vérification ASCII sans copie, comparaison insensible à la casse et décodage de chaînes
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)` : Localise un octet, des séquences CRLF et des séparateurs de ligne vide

### Outils de conversion entre tampons fixes et texte en octets

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be` : Lit des entiers à un décalage donné dans un `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le` : Lecture/écriture directe little-endian sur `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)` : Conversion bidirectionnelle entre octets Latin-1 et chaînes JS mono-octet

## Évaluation des performances

${ ./bench.md }

Le code source des benchmarks et les scripts de traçage sont disponibles dans [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
