Apple M2 Max（ARM64）ଓ AMD Ryzen AI Max+ 395（x86_64） ଆଧାରରେ, ଡିଫଲ୍ଟ କ୍ୟାନଭାସ୍ ଆକାରରେ `@captcha`（Native C/SIMD ଓ Wasm-GC） ଓ Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) ର ଉତ୍ପାଦନ, ରେଣ୍ଡରିଂ ଓ ଯାଞ୍ଚ ଥ୍ରୁପୁଟ୍ ତୁଳନା କରାଯାଉଛି:

![MoonBit captcha ଓ Rust captcha_verify ଥ୍ରୁପୁଟ୍ ତୁଳନା](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- ସମ୍ପୂର୍ଣ୍ଣ ଉତ୍ପାଦନ ପ୍ରକ୍ରିୟାରେ କଣିକା ରେଣ୍ଡରିଂ ଓ ଡାଇନାମିକ୍ WebP ଏନ୍କୋଡିଂର ସମୟ ଅଲଗା ଅଲଗା ଗଣନା କରାଯାଏ; Native ବ୍ୟାକଏଣ୍ଡରେ ଷ୍ଟ୍ରକ୍ଚର୍ ଆରେ କଣିକା ଫେଜ୍, NEON / AVX2 ସ୍କାଇ-ଲାଇଟ୍ ଡ୍ରଇଂ ଓ ବ୍ରାଞ୍ଚ୍-ରହିତ ଲାଇଟ୍-ସ୍ପଟ୍ ଆଲିଆସିଂ ସକ୍ରିୟ କରାଯାଏ
- ହିଂଟ୍ କୋଅର୍ଡିନେଟ୍ ନିର୍ଣ୍ଣୟ（`targets`） ଓ କ୍ଲିକ୍ ଯାଞ୍ଚ（`verify`）ରେ କେବଳ BLAKE3 ଓ WyRand ସ୍ଥିତି ଗଣନା ସମ୍ପୃକ୍ତ; ପିକ୍ସେଲ୍ ବଫର୍ ଏନ୍କୋଡ୍ କିମ୍ବା ଡିକୋଡ୍ କରିବା ଆବଶ୍ୟକ ନୁହେଁ
- Wasm-GC ଓ Native ସମାନ କନଫିଗରେସନ୍, ସଲ୍ଟ ଓ ସିଡ୍ ଅଧୀନରେ ପ୍ରତ୍ୟେକ କୋଅର୍ଡିନେଟ୍‌ରେ ସମାନ ହିଟ୍ ସ୍ଥାନ ଉତ୍ପାଦନ କରନ୍ତି
