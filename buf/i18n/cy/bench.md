Ar sail Apple M2 Max (ARM64 / macOS) ac AMD Ryzen AI Max+ 395 (x86_64 / Linux), cymhariaeth drawsnewid darllen-a-sgrifennu a phacio `@buf.ByteBuf`, `@buf.ReadBuf` a'r llyfrgell safonol swyddogol MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) o dan dargedau Native a Wasm-GC release:

![Cymhariaeth drawsnewid MoonBit buf a buffer y llyfrgell safonol](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` a `push_u64_le_4k`: ysgrifennu cyfanrifau little-endian yn dilynol, i brofi strategaeth ymchwyddo un fwrdd a chost ysgrifennu pecynnu baidiau mewn-llein
- `push_bytes_64k` a `frame_mux_4k`: ychwanegu slice mawr, ynghyd â llwybr ail-ddefnyddio ar gyfer atodi pennawd, cadw lle a llenwi yn ôl yn y lleoliad gwreiddiol gan `patch_uint32_le`
- `push_utf8_4k`: copïo baytiau wedi'u codio mewn swmp trwy'r llwybr cyflym ASCII, gan osgoi sganio nod yn unigol ac ymchwyddo droeon
- `find_byte_4k` a `find_crlf_4k`: mae `ReadBuf` yn defnyddio SWAR i ganfod gwahanwyr yn gyfochrog o fewn gair, gan leihau penderfyniadau cangen ar sail pob bayt
