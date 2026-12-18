Na základe Apple M2 Max (ARM64) a AMD Ryzen AI Max+ 395 (x86_64) porovnanie priepustnosti generovania, vykresľovania a overovania pre `@captcha` (Native C/SIMD a Wasm-GC) aj Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) pri predvolenej veľkosti plátna:

![Porovnanie priepustnosti MoonBit captcha a Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Pri celom procese generovania sa samostatne meria čas vykresľovania častíc aj kódovania dynamického WebP; natívny backend využíva fázy častíc v poli štruktúr, vykresľovanie okolitého svetla pomocou NEON / AVX2 a bezvetvové prekrývanie svetelných škvŕn
- Odvodzovanie súradníc (`targets`) a overenie kliknutia (`verify`) zahŕňajú iba výpočty stavov BLAKE3 a WyRand, bez kódovania aj dekódovania pixelového buffera
- Wasm-GC aj Native pri rovnakom nastavení, soli a semene generujú pre každú súradnicu zhodné pozície zásahov
