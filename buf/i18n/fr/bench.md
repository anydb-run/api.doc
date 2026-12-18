Sur la base d'Apple M2 Max (ARM64 / macOS) et d'AMD Ryzen AI Max+ 395 (x86_64 / Linux), comparaison du débit de lecture/écriture et d'encapsulation de `@buf.ByteBuf`, `@buf.ReadBuf` et de la bibliothèque standard officielle de MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`), sous les cibles Native et Wasm-GC release :

![Comparaison du débit entre le buf de MoonBit et le buffer de la bibliothèque standard](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` et `push_u64_le_4k` : écriture consécutive d'entiers little-endian, afin de vérifier la stratégie d'agrandissement d'un seul tableau et le coût d'écriture lié à l'empaquetage inline des octets
- `push_bytes_64k` et `frame_mux_4k` : ajout de grandes tranches, ainsi que réutilisation du chemin pour l'assemblage d'en-têtes, les emplacements réservés et le remplissage in situ via `patch_uint32_le`
- `push_utf8_4k` : le canal rapide ASCII effectue une copie par lots directe des octets encodés, évitant ainsi l'analyse caractère par caractère et les agrandissements répétés
- `find_byte_4k` et `find_crlf_4k` : `ReadBuf` utilise des masques d'octets parallèles au sein des mots (SWAR) pour détecter les séparateurs, réduisant ainsi les tests conditionnels octet par octet
