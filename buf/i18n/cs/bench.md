Na základě Apple M2 Max (ARM64 / macOS) a AMD Ryzen AI Max+ 395 (x86_64 / Linux), porovnání propustnosti čtení, zápisu a balení u `@buf.ByteBuf`, `@buf.ReadBuf` a oficiální standardní knihovny MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) za cílových konfigurací Native a Wasm-GC release:

![Porovnání propustnosti MoonBit buf a buffer ve standardní knihovně](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` a `push_u64_le_4k`: souvislý zápis celých čísel v little-endian formátu, ověření strategie rozšiřování jednoho pole a zátěže při zápisu způsobené inline balením bajtů
- `push_bytes_64k` a `frame_mux_4k`: pokrývají přidávání rozsáhlých řezů, jakož i znovu využitelné cesty pro spojování hlaviček, rezervaci míst a zpětné vyplňování in-place pomocí `patch_uint32_le`
- `push_utf8_4k`: rychlá cesta pro ASCII umožňuje přímo hromadné kopírování zakódovaných bajtů, čímž se eliminuje skenování po jednotlivých znacích a opakované rozšiřování pole
- `find_byte_4k` a `find_crlf_4k`: `ReadBuf` využívá SWAR masky bajtů uvnitř slova pro paralelní detekci oddělovačů, čímž omezuje větvení při kontrolách po jednom bajtu
