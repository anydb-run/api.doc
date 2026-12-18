Apple M2 Max -alustalla (ARM64 / ARMv8 NEON) ja AMD Ryzen AI Max+ 395 -alustalla (x86_64 / AVX-512F+BW + AVX2) vertaillaan `@blake3`:n, virallisen Rustin `blake3`:n ja [b3_tree](https://github.com/u220/b3_tree):n läpäisykykyä jatkuvassa syötteessä, lohkoittaisissa alipuissa (`hash_blocks`) ja emopunktienvälisessä yhdistämisessä (`merge_root`):

![MoonBit blake3:n, Rustin blake3:n ja b3_tree:n läpäisykykyvertailu](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- Lyhyet viestit (`hash_64b`–`hash_1k`): yksilohkoinen skaalarekisteripolku puristetaan suoraan, välttämällä ajoitusviiveet ja SIMD-latausviiveet
- Useat lohkot ja suuret viestit (`hash_16k`–`hash_4m`): natiivikohde valitsee ajoitusajassa ARMv8 NEON- tai x86 AVX2 / AVX-512 -monilohkoisen rinnakkaispuristuskärjen prosessorin ominaisuuksien perusteella
- `hash_blocks_4m` ja `merge_root`: arvioidaan Merkle-alipuiden kiinteän kokoisen jakamisen ja juuriyhteenvetojen inkrementaalisen yhdistämisen läpäisykykyä; tulosten on oltava tavukoodin tasolla yhdenmukaisia `b3_tree`:n määrittelyn kanssa
- Wasm-GC-kohde käyttää skaalarekisteripolkua, tukeen sekä alustojenvälistä siirrettävyyttä että tulosten yhdenmukaisuutta
