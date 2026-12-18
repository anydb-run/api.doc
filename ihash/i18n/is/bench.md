Með hliðsjón af Apple M2 Max (ARM64 / ARMv8 Crypto) og AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI) er borið saman framleiðsla `@ihash`, Rust [ihash](https://github.com/u220/ihash) og staðlaðu MoonBit-bóku `@builtin.Hasher` fyrir skilaboð af mismunandi stærðum og CTR-lyklaflæðisfyllingu:

![Samanburður á framleiðslu MoonBit ihash, Rust ihash og staðlaðu bóku](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Skammtímasvið skilaboða (frá `hash_16b` til `hash_256b`): er sérstaklega metinn fastur kostnaður kallasamnings, undirbúnings stakafars og einrar AES-fellingar
- Miðlungs- og stórsniðsvið skilaboða (frá `hash_1k` til `hash_1m`): Native-markmiðið nýtir fjölleiðaðar vélbúnaðarleiðbeiningar í vélrað til að fella inntaksblokkir samhliða og nýta hámarksminnisadgangs- og afkóðunarböndbreidd
- `stream_1m`: er metin úttaksframleiðsla `Stream::fill` þegar AES-CTR-lyklaflæði er búið til í hópum með vélbúnaðarleiðbeiningum
- Wasm-GC-markmiðið keyrir T-Table AES-útfærslu án hræðarúthlutana og tryggir að bitarnir séu eins og í Native- og Rust-viðmiðunarútfærslunum
