Kwa kutumia Apple M2 Max (ARM64 / ARMv8 NEON) na AMD Ryzen AI Max+ 395 (x86_64 / AVX-512F+BW + AVX2), linganisha throughput ya `@blake3` dhidi ya `blake3` rasmi ya Rust na [b3_tree](https://github.com/u220/b3_tree) katika inputi mfululizo, miti midogo ya vipande (`hash_blocks`), na uunganishaji wa nodi baba (`merge_root`):

![Linganisho la throughput ya MoonBit blake3 na Rust blake3 na b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Ujumbe mfupi (`hash_64b` hadi `hash_1k`): njia ya kurekodi kipekee ya kipande kimoja hupakana moja kwa moja, ikiepuka ucheleweshaji wa upangaji na kuziba SIMD
- Vipande vingi na ujumbe mkubwa (`hash_16k` hadi `hash_4m`): lengo la Native hugasheka wakati wa uendeshaji kati ya nyenzo za upakaji sambamba za vipande vingi za ARMv8 NEON au x86 AVX2 / AVX-512 kulingana na sifa za kichakataji
- `hash_blocks_4m` na `merge_root`: hukadiria throughput ya kugawanya miti ya Merkle kwa ukubwa uliowekwa na kuunganisha kumbukumbu za mizizi kwa hatua; matokeo yanabaki sawa byte kwa byte na utaratibu rasmi wa `b3_tree`
- Lengo la Wasm-GC hutekeleza njia ya kurekodi kipekee, huku likihakikisha uhamishaji kati ya majukwaa na uthabiti wa matokeo
