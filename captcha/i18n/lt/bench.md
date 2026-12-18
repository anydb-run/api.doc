Remiantis Apple M2 Max (ARM64) ir AMD Ryzen AI Max+ 395 (x86_64), esant numatytajam drobės dydžiui, palyginamas `@captcha` (Native C/SIMD ir Wasm-GC) bei Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) našumas generuojant, atvaizduojant ir tikrinant:

![MoonBit captcha ir Rust captcha_verify našumo palyginimas](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Visame generavimo procese atskirai apskaičiuojamos dalelių atvaizdavimo ir dinaminio WebP kodavimo trukmės; Native backend naudojama struktūrų masyvų dalelių fazė, NEON / AVX2 aplinkos apšvietimo piešimas bei bešaknis šviesos dėmių aliasing
- Koordinatų išvedimo (`targets`) ir spustelėjimo patikros (`verify`) etapai apima tik BLAKE3 bei WyRand būsenos skaičiavimus, todėl pikselių buferio kodavimo ar dekodavimo nereikia
- Wasm-GC ir Native, naudojant tas pačias konfigūracijas, druskos vertes bei sėklas, sugeneruoja taikinių pozicijas, sutinkančias kiekvienoje koordinaatėje
