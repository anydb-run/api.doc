Ag baint úsáide as Apple M2 Max (ARM64 / ARMv8 Crypto) agus AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), déantar `@ihash`, ihash Rust [ihash](https://github.com/u220/ihash) agus `@builtin.Hasher` sa leabharlann chaighdeánach MoonBit i gcomparáid maidir le táirgiúlacht i gcás teachtaireachtaí ilmhéide agus líonadh srutha eochair CTR:

![Comparáid tháirgiúlachta idir MoonBit ihash, Rust ihash agus an leabharlann chaighdeánach](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Raon na dteachtaireachtaí gearra (`hash_16b` go `hash_256b`): díriú ar chostas seasta na gconarthaí glaoite, ullmhú frámaí staca agus fillte aon-chearcaill AES
- Raon na dteachtaireachtaí meánmhéide agus móra (`hash_1k` go `hash_1m`): baineann an spriocdháileog Native píblíneacha treorach crua-earraí ilchainéil chun bloic ionchuir a fhilleadh go comhthráthach, ag baint úsáide as uasteorainn bandaí cuimhne agus dechóduithe
- `stream_1m`: meastóireacht ar tháirgiúlacht aschuir `Stream::fill` agus é ag giniúint srutha eochair AES-CTR go babhta trí threoracha crua-earraí
- Ritheann an sprioc Wasm-GC cur i bhfeidhm T-Table AES gan leithdháileadh stórais, ag cinntiú comhsheasmhachta bhít le cur i bhfeidhm tagartha Native agus Rust
