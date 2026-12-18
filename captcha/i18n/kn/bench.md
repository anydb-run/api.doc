Apple M2 Max (ARM64) ಮತ್ತು AMD Ryzen AI Max+ 395 (x86_64) ಆಧಾರದ ಮೇಲೆ, ಡೀಫಾಲ್ಟ್ ಕ್ಯಾನ್ವಾಸ್ ಗಾತ್ರದಲ್ಲಿ `@captcha` (Native C/SIMD ಮತ್ತು Wasm-GC) ಹಾಗೂ Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) ನ ಜನರೇಶನ್, ರೆಂಡರಿಂಗ್ ಮತ್ತು ವೆರಿಫಿಕೇಶನ್ ಥ್ರೂಪುಟ್‌ಗಳನ್ನು ಹೋಲಿಸಲಾಗಿದೆ:

![MoonBit captcha ಮತ್ತು Rust captcha_verify ಥ್ರೂಪುಟ್ ಹೋಲಿಕೆ](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- ಸಂಪೂರ್ಣ ಜನರೇಶನ್ ಪ್ರಕ್ರಿಯೆಯಲ್ಲಿ ಕಣ ರೆಂಡರಿಂಗ್ ಮತ್ತು ಡೈನಾಮಿಕ್ WebP ಎನ್‌ಕೋಡಿಂಗ್‌ನ ಕಾಲವಹನವನ್ನು ಪ್ರತ್ಯೇಕವಾಗಿ ಲೆಕ್ಕಹಾಕಲಾಗಿದೆ; Native ಬ್ಯಾಕೆಂಡ್‌ನಲ್ಲಿ array-of-structs ಕಣ ಹಂತ, NEON / AVX2 ಸ್ಕೈ‌ಲೈಟ್ ರೆಂಡರಿಂಗ್ ಮತ್ತು branchless ಸ್ಪೆಕ್ಯುಲರ್ ಆಲಿಯಾಸಿಂಗ್ ಅನ್ನು ಸಕ್ರಿಯಗೊಳಿಸಲಾಗಿದೆ
- ಸೂಚನೆ ನಿರ್ದೇಶಾಂಕ ವ್ಯುತ್ಪತ್ತಿ (`targets`) ಮತ್ತು ಕ್ಲಿಕ್ ವೆರಿಫಿಕೇಶನ್ (`verify`) BLAKE3 ಮತ್ತು WyRand ಸ್ಥಿತಿ ಲೆಕ್ಕಾಚಾರಗಳನ್ನು ಮಾತ್ರ ಒಳಗೊಂಡಿವೆ; ಪಿಕ್ಸೆಲ್ ಬಫರ್ ಅನ್ನು ಎನ್‌ಕೋಡ್ ಅಥವಾ ಡಿಕೋಡ್ ಮಾಡುವ ಅಗತ್ಯವಿಲ್ಲ
- Wasm-GC ಮತ್ತು Native ಒಂದೇ ಕಾನ್ಫಿಗರೇಶನ್, salt ಮೌಲ್ಯ ಮತ್ತು seed ಅಡಿಯಲ್ಲಿ ನಿರ್ದೇಶಾಂಕ-ಬೇರೆ-ನಿರ್ದೇಶಾಂಕಕ್ಕೆ ಸಮಾನ hit positionsಗಳನ್ನು ಉತ್ಪಾದಿಸುತ್ತವೆ
