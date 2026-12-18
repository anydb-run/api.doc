Az Apple M2 Max (ARM64) és az AMD Ryzen AI Max+ 395 (x86_64) alapjával, alapértelmezett vászonméret mellett összehasonlítjuk a `@captcha` (Native C/SIMD és Wasm-GC), valamint a Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) generálási, renderelési és ellenőrzési áteresztőképességét:

![A MoonBit captcha és a Rust captcha_verify áteresztőképességének összehasonlítása](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- A teljes generálási folyamat során külön mérjük a részecske-renderelés és a dinamikus WebP-kódolás időigényét; a Native háttérrendszer bekapcsolja a struktúratömb-alapú részecskefázist, a NEON/AVX2 naptérfény-festését, valamint az ág nélküli fénypont-antialiasinget
- A koordináták meghatározása (`targets`) és a kattintás ellenőrzése (`verify`) kizárólag a BLAKE3 és a WyRand állapotának kiszámítását foglalja magában, nem szükséges pixelpuffer kódolása vagy dekódolása
- Az azonos konfiguráció, sóérték és mag esetén a Wasm-GC és a Native azonos koordinátákon állít elő találati pozíciókat
