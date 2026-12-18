Na temelju Apple M2 Max (ARM64 / macOS) i AMD Ryzen AI Max+ 395 (x86_64 / Linux), u ciljevima Native i Wasm-GC release uspoređuje se prohodnost čitanja/pisanja i enkapsulacije za `@buf.ByteBuf`, `@buf.ReadBuf` te službenu standardnu biblioteku MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`):

![Usporedba prohodnosti MoonBit buf-a i standardne biblioteke buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` i `push_u64_le_4k`: uzastopno upisivanje malih endijanskih cijelih brojeva, provjera strategije proširenja pojedinačnog niza i troškova upisa pri inline pakiranju bajtova
- `push_bytes_64k` i `frame_mux_4k`: pokrivaju dodavanje velikih presjeka te ponovnu uporabu putanje za spajanje zaglavlja, rezerviranje mjesta i ispunjavanje na izvornoj poziciji putem `patch_uint32_le`
- `push_utf8_4k`: brzi put za ASCII izravno masovno kopira kodirane bajtove, izbjegavajući skeniranje znak po znak i ponovno proširenje kapaciteta
- `find_byte_4k` i `find_crlf_4k`: `ReadBuf` koristi SWAR maskiranje bajtova unutar riječi za paralelno otkrivanje razdjelnika, čime se smanjuje broj grananja po bajt
