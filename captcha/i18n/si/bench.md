Apple M2 Max (ARM64) සහ AMD Ryzen AI Max+ 395 (x86_64) පද්ධති මත, ඩිෆෝල්ට් කැන්වාස් ප්‍රමාණය යටතේ `@captcha` (Native C/SIMD සහ Wasm-GC) සහ Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) හි නිර්මාණය, රෙන්ඩර් සහ සත්‍යාපන ප්‍රවාහ ප්‍රමාණය සංසන්දනය කරයි:

![MoonBit captcha සහ Rust captcha_verify ප්‍රවාහ ප්‍රමාණ සංසන්දනය](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- සම්පූර්ණ නිර්මාණ ක්‍රියාවලිය තුළ අංශු රෙන්ඩර් කිරීම සහ ගතික WebP කේතනය සඳහා ගත වන කාලය වෙන වෙනම සංඛ්‍යාලේඛනය කරයි; Native පසුබිම සඳහා ව්‍යුහ-සරණි අංශු අදියර, NEON / AVX2 දිවාලෝක චිත්‍රණය සහ ශාඛා රහිත ආලෝක සිතියම් මිශ්‍රණය සක්‍රිය කරයි
- සඟනලු සංඛ්‍යාත නිර්දේශනය (`targets`) සහ ක්ලික් සත්‍යාපනය (`verify`) BLAKE3 සහ WyRand තත්ත්ව ගණනය කිරීම් පමණක් ඇතුළත් වන අතර, පික්සල් බෆර් කේතනය හෝ විකේතනය අවශ්‍ය නොවේ
- Wasm-GC සහ Native එකම වින්‍යාසය, ලවණය සහ බීජය යටතේ සෑම සංඛ්‍යාතයක්ම එකම පහර ස්ථානයක් නිෂ්පාදනය කරයි
