Az Apple M2 Max (ARM64 / macOS) és az AMD Ryzen AI Max+ 395 (x86_64 / Linux) hardvereken, natív és Wasm-GC release célplatformokon összehasonlítjuk a `@buf.ByteBuf`, a `@buf.ReadBuf` és a MoonBit hivatalos standardkönyvtár `@buffer.Buffer` (`moonbitlang/core/buffer`) olvasás/írás és csomagolás áteresztőképességét:

![A MoonBit buf és a standardkönyvtár buffer áteresztőképességének összehasonlítása](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` és `push_u64_le_4k`: kisvégű egész számok folyamatos írása; egyetlen tömb bővítési stratégiájának és az inline bájtpakolás írási terhének ellenőrzése
- `push_bytes_64k` és `frame_mux_4k`: nagy szeletek tömbhöz adása, valamint a fejlécek összeillesztése, a helyfoglalás és a `patch_uint32_le` helyben történő visszakerítése útvonalának ismételt használata
- `push_utf8_4k`: az ASCII gyorsútvonal közvetlenül, tömbben másolja a kódolt bájtokat, elkerülve a karakterenkénti átvizsgálást és az ismételt bővítést
- `find_byte_4k` és `find_crlf_4k`: a `ReadBuf` SWAR-alapú, szón belüli bájtkomposztoszkóppal párhuzamosan keresi az elválasztókat, csökkentve a bájtonkénti ágazati döntések számát
