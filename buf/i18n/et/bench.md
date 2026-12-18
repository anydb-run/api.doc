Apple M2 Max (ARM64 / macOS) ja AMD Ryzen AI Max+ 395 (x86_64 / Linux) alusel võrreldakse Native ja Wasm-GC release sihtmärkidel `@buf.ByteBuf`, `@buf.ReadBuf` ning MoonBiti ametliku standardraamatu `@buffer.Buffer` (`moonbitlang/core/buffer`) lugemis- ja kirjutamistoodlikkust ning kapseldamist:

![MoonBiti buf ja standardraamatu bufferi tootlikkuse võrdlus](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` ja `push_u64_le_4k`: järjestikune väikese otsaga täisarvude kirjutamine, et kontrollida ühe massiivi laiendusstrateegiat ning sisemise baitide pakkimise kirjutamiskulu
- `push_bytes_64k` ja `frame_mux_4k`: katavad suure lõigu lisamise ning päise liitmise, hoiukoha täitmise ja kohapealse tagasitäitmise `patch_uint32_le` korduvkasutusrajaga
- `push_utf8_4k`: ASCII kiirtee kaudu kodeeritud baitide otse massiline kopeerimine, vältides märgipõhist skaneerimist ja korduvat laiendamist
- `find_byte_4k` ja `find_crlf_4k`: `ReadBuf` kasutab SWAR-i baitmaski sõna sees, et paralleelselt tuvastada eraldajaid, vähendades baitipõhist harude hindamist
