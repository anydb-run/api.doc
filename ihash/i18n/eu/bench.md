Apple M2 Max (ARM64 / ARMv8 Crypto) eta AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) oinarritzat hartuta, `@ihash`, Rust-eko [ihash](https://github.com/u220/ihash) eta MoonBit-eko liburutegi estandarraren `@builtin.Hasher` mezu tamaina desberdinetan eta CTR giltza-fluxuaren betetzeran lortzen duten irteera-tasak alderatzen dira:

![MoonBit-eko ihash, Rust-eko ihash eta liburutegi estandarraren irteera-tasak konparatzen](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Mezu laburren tartea (`hash_16b`-tik `hash_256b`-ra): deialdi-konbentzioaren, stack-erpinaren prestakuntzaren eta AES itzulera bakarreko tolesturaren kostu finkoa neurtzea da helburu nagusia
- Mezu ertain eta handien tartea (`hash_1k`-tik `hash_1m`-ra): Native helburuak kanal anitzeko hardware-instrukzioen pipeline bidez sarrerako blokeak paraleloan tolestu egiten ditu, memoria-sarrera eta dekodifikazioaren bandaren zabalera muga gorena baliatuz
- `stream_1m`: `Stream::fill` funtzioak hardware-instrukzioen bidez AES-CTR giltza-fluxua multzokaz sortzean lortzen den irteera-tasak ebaluatzea
- Wasm-GC helburuak pilean inolako esleipenik egin gabe T-Table AES implementazioa exekutatzen du, Native eta Rust-eko erreferentzia-implentzioekin bit bituan bat etortzea bermatuz
