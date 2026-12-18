Apple M2 Max (ARM64 / macOS) ir AMD Ryzen AI Max+ 395 (x86_64 / Linux) platformose lyginamas `@buf.ByteBuf`, `@buf.ReadBuf` ir oficialios „MoonBit“ standartinės bibliotekos `@buffer.Buffer` (`moonbitlang/core/buffer`) skaitymo, rašymo ir kadravimo pralaidumas naudojant Native bei Wasm-GC release tikslus:

![„MoonBit buf“ ir standartinės bibliotekos „buffer“ pralaidumo palyginimas](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` ir `push_u64_le_4k`: nuosekliai rašomi mažosios pabaigos sveikieji skaičiai, tikrinamos vieno masyvo plėtimo strategijos ir įterptojo baitų pakavimo rašymo sąnaudos
- `push_bytes_64k` ir `frame_mux_4k`: apima didelių duomenų atkarpų pridėjimą, taip pat pakartotinai naudojamą antraštės sujungimo, vietos rezervavimo ir atnaujinimo vietoje funkcija `patch_uint32_le` kelią
- `push_utf8_4k`: spartuoju ASCII keliu užkoduoti baitai kopijuojami tiesiogiai ir masiškai, išvengiant skenavimo po vieną simbolį bei pakartotinio masyvo plėtimo
- `find_byte_4k` ir `find_crlf_4k`: `ReadBuf` naudoja SWAR baitų kaukes žodžio viduje, kad lygiagrečiai aptiktų skirtukus ir sumažintų šakojimąsi tikrinant kiekvieną baitą
