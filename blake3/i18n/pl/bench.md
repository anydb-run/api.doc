Na podstawie Apple M2 Max (ARM64 / ARMv8 NEON) oraz AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2) porównano przepustowość `@blake3`, oficjalnego Rust `blake3` oraz [b3_tree](https://github.com/u220/b3_tree) przy danych ciągłych, poddrzewach blokowych (`hash_blocks`) i łączeniu węzłów nadrzędnych (`merge_root`):

![Porównanie przepustowości MoonBit blake3, Rust blake3 i b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Krótkie komunikaty (od `hash_64b` do `hash_1k`): pojedynczy blok jest kompresowany bezpośrednio w ścieżce rejestrów skalarnych, co pozwala uniknąć opóźnień związanych z planowaniem i ładowaniem SIMD
- Wiele bloków i duże komunikaty (od `hash_16k` do `hash_4m`): cel natywny w czasie wykonywania rozdziela zadania między równoległe jądra kompresji wieloblokowej dla ARMv8 NEON lub x86 AVX2 / AVX-512, w zależności od cech procesora
- `hash_blocks_4m` i `merge_root`: ocena przepustowości przy dzieleniu drzewa Merkle na poddrzewa o stałym rozmiarze oraz przyrostowym łączeniu skrótów korzenia; wynik jest zgodny bajt po bajcie ze specyfikacją `b3_tree`
- W przypadku celu Wasm-GC uruchamiana jest ścieżka rejestrów skalarnych, co zapewnia zarówno przenośność międzyplatformową, jak i spójność wyniku
