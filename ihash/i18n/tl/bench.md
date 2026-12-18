Batay sa Apple M2 Max (ARM64 / ARMv8 Crypto) at AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), ikumpara ang throughput ng `@ihash`, Rust [ihash](https://github.com/u220/ihash), at standard library ng MoonBit na `@builtin.Hasher` sa iba't ibang laki ng mensahe at sa ilalim ng CTR key-stream padding:

![Paghahambing ng throughput ng MoonBit ihash, Rust ihash, at standard library](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Sa saklaw ng maiikling mensahe (`hash_16b` hanggang `hash_256b`): pangunahing sinusukat ang fixed overhead ng calling convention, stack frame preparation, at single-round AES folding
- Sa saklaw ng katamtaman hanggang malalaking mensahe (`hash_1k` hanggang `hash_1m`): pinapalakasan ng Native target ang parallel folding ng mga input block gamit ang multi-channel hardware instruction pipeline, na nagsasabuhay sa memory access at decoding bandwidth ceiling
- `stream_1m`: sinusuri ang output throughput ng `Stream::fill` sa batch generation ng AES-CTR key stream gamit ang hardware instruction
- Pinapatakbo sa Wasm-GC target ang zero-heap-allocation T-Table AES implementation, na tinitiyak ang bit-level consistency sa mga reference implementation ng Native at Rust
