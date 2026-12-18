Basat en Apple M2 Max (ARM64 / ARMv8 NEON) i AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), es compara el rendiment de `@blake3` amb el `blake3` oficial de Rust i [b3_tree](https://github.com/u220/b3_tree) en entrades contínues, subarbres fragmentats (`hash_blocks`) i consolidació de nodes pare (`merge_root`):

![Comparació del rendiment de MoonBit blake3, Rust blake3 i b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Missatges curts (de `hash_64b` a `hash_1k`): compressió directa mitjançant el camí d'registers escalar d'un sol bloc, evitant la latència de planificació i de càrrega SIMD
- Múltiples blocs i missatges grans (de `hash_16k` a `hash_4m`): l'objectiu natiu distribueix en temps d'execució, segons les característiques del processador, els nuclis de compressió paral·lela de múltiples blocs per a ARMv8 NEON o x86 AVX2 / AVX-512
- `hash_blocks_4m` i `merge_root`: s'avalua el rendiment de dividir subarbres de Merkle en fragments de mida fixa i consolidar incrementalment els resums de les arrels; la sortida manté la coherència de bytes amb l'especificació de `b3_tree`
- L'objectiu Wasm-GC executa el camí d'registers escalar, equilibrant la portabilitat multiplataforma i la coherència de la sortida
