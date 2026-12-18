Na platformach Apple M2 Max (ARM64 / macOS) oraz AMD Ryzen AI Max+ 395 (x86_64 / Linux) porównano przepustowość odczytu i zapisu oraz narzut opakowywania `@buf.ByteBuf`, `@buf.ReadBuf` i oficjalnej biblioteki standardowej MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) dla celów kompilacji Native i Wasm-GC release:

![Porównanie przepustowości buf w MoonBit i buffer w bibliotece standardowej](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` i `push_u64_le_4k`: ciągły zapis liczb całkowitych little-endian; weryfikacja strategii rozszerzania pojedynczej tablicy oraz narzutu zapisu przy pakowaniu bajtów inline
- `push_bytes_64k` i `frame_mux_4k`: dodawanie dużych fragmentów (slice) oraz ponowne wykorzystanie ścieżki dołączania nagłówka, rezerwacji miejsca i wypełniania in-place przez `patch_uint32_le`
- `push_utf8_4k`: szybka ścieżka dla ASCII – bezpośrednie kopiowanie partiami zakodowanych bajtów, eliminując skanowanie znak po znaku i powtórne rozszerzanie
- `find_byte_4k` i `find_crlf_4k`: `ReadBuf` wykorzystuje maskowanie bajtów wewnątrz słowa (SWAR) do równoległego wykrywania separatorów, ograniczając rozgałęzienia warunkowe dla każdego bajtu
