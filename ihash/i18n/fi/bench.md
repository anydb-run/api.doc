Apple M2 Maxin (ARM64 / ARMv8 Crypto) ja AMD Ryzen AI Max+ 395:n (x86_64 / AVX-512 VAES + AES-NI) pohjalta vertailussa `@ihash`, Rustin [ihash](https://github.com/u220/ihash) sekä MoonBitin vakio kirjaston `@builtin.Hasher` läpäisykyky eri kokoisilla viesteillä ja CTR-avaintulotäytöllä:

![MoonBitin ihashin, Rustin ihashin ja vakio kirjaston läpäisykykyvertailu](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Lyhyiden viestien alueella (`hash_16b`–`hash_256b`): mitataan erityisesti kutsusopimuksesta, pinon kehyksen valmistelusta ja yhden kierroksen AES-kimputuksesta aiheutuvaa kiinteää ylikustannusta
- Keskipitkien ja pitkien viestien alueella (`hash_1k`–`hash_1m`): Native-tavoite käsittelee syöteblokkeja rinnakkain useiden kanavien laitteisto-ohjeiden putkistolla, hyödyntäen muistinkäytön ja dekoodauksen kaistanleveyden ylärajan
- `stream_1m`: arvioidaan `Stream::fill`-funktion läpäisykykyä, kun AES-CTR-avaintuloa tuotetaan laitteisto-ohjeilla erittäin
- Wasm-GC-tavoite ajaa ilman kumulujaa tehdyn T-Table-AES-toteutuksen, mikä taataa bittitarkan vastaavuuden Native- ja Rust-viitetoteutusten kanssa
