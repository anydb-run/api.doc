Li ser Apple M2 Max (ARM64) û AMD Ryzen AI Max+ 395 (x86_64), di pîvana kanvasê ya default de, berawirdkirina derbasdariya hilberîn, nîşandan û piştrastkirinê ya `@captcha` (Native C/SIMD û Wasm-GC) û Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![Berawirdkirina derbasdariya MoonBit captcha û Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Di pêvajoya tevahî ya hilberînê de, dema nîşandana parçikan û kodkirina WebP ya dînamîk bi veqetandî tên pîvan; di backenda Native de, fazên parçikan ên rêzeya structan, xêzkirina ronahiya ezmanî bi NEON / AVX2 û nermkirina qirîjanan a bêşax a xalên ronahiyê tên çalak kirin
- Derxistina koordînatên îsaretan (`targets`) û piştrastkirina tikandinê (`verify`) tenê hesabkirina rewşa BLAKE3 û WyRand dihewînin; kodkirin an jî vekodkirina tampona pikselan ne pêwîst e
- Wasm-GC û Native, di heman mîheng, xwê û tohumê de, cihên lêxistinê yên li ser her koordînatê bi awayekî tam yekser derdixin
