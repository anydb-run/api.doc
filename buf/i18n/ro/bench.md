Pe baza Apple M2 Max (ARM64 / macOS) și AMD Ryzen AI Max+ 395 (x86_64 / Linux), se compară debitul de citire/scriere și de încapsulare pentru `@buf.ByteBuf`, `@buf.ReadBuf` și `@buffer.Buffer` din biblioteca standard oficială MoonBit (`moonbitlang/core/buffer`), pe țintele Native și Wasm-GC release:

![Comparația debitului dintre buf-ul MoonBit și buffer-ul din biblioteca standard](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` și `push_u64_le_4k`: scriere continuă de întregi little-endian, pentru a verifica strategia de extindere a unui singur tablou și costul de scriere al împachetării inline a octeților
- `push_bytes_64k` și `frame_mux_4k`: adăugare de felii mari, precum și reutilizarea căii de concatenare a antetului, rezervare de spațiu și completare în loc prin `patch_uint32_le`
- `push_utf8_4k`: canal rapid ASCII care copiază direct în masă octeții codificați, evitând scanarea caracter cu caracter și extinderile repetate
- `find_byte_4k` și `find_crlf_4k`: `ReadBuf` utilizează mascarea paralelă a octeților în cuvânt prin SWAR pentru a detecta separatorii, reducând deciziile condiționale octet cu octet
