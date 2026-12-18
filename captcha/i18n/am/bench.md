በ Apple M2 Max（ARM64） እና AMD Ryzen AI Max+ 395（x86_64） ላይ፣ በነባሪ የካናስ መጠን `@captcha`（Native C/SIMD እና Wasm-GC） እና Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) የመፍጠር፣ የማቅረብ እና የማረጋገጥ ትራፊክን ያነጻጽራል፦

![የ MoonBit captcha እና Rust captcha_verify ትራፊክ ንጽጽር](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- ሙሉ የመፍጠር ሂደቱ የፓርቲክል ማቅረብ እና የዳይናሚክ WebP ኢንኮዲንግ ጊዜን በተናጠል ይቆጠራል፤ Native ባክኔዱ የስትራክቸር አሬይ የፓርቲክል ፌዝ፣ NEON / AVX2 የሰማይ ብርሃን ማቅረብ እና ቅርጽ-ለለ የብርሃን ነጥብ ማደባለቅን ያንቃል።
- የመመሪያ አካባቢ መገመት（`targets`） እና የመጫን ማረጋገጫ（`verify`） የ BLAKE3 እና WyRand ሁኔታ ስሌትን ብቻ ስለሚያካትቱ፣ የፒክስል ቡፈርን ኢንኮድ ወይም ዲኮድ ማድረግ አያስፈልግም።
- Wasm-GC እና Native በተመሳሳይ ኮንፊግረሽን፣ ጨው እና ሲድ ሥር በየአካባቢው ተመሳሳይ የመመቻት ቦታዎችን ይፈጥራሉ።
