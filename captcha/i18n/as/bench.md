Apple M2 Max（ARM64） আৰু AMD Ryzen AI Max+ 395（x86_64）-ৰ ওপৰত, ডিফল্ট কেনভাছ আকাৰত `@captcha`（Native C/SIMD আৰু Wasm-GC） আৰু Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify)-ৰ সৃষ্টি, ৰেণ্ডাৰিং আৰু প্ৰমাণীকৰণ থ্ৰুপুটৰ তুলনা:

![MoonBit captcha আৰু Rust captcha_verify-ৰ থ্ৰুপুট তুলনা](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- সম্পূৰ্ণ সৃষ্টি প্ৰক্ৰিয়াত কণা ৰেণ্ডাৰিং আৰু গতিশীল WebP এনক'ডিংৰ খৰচ কৰা সময় পৃথকে পৃথকে গণনা কৰা হৈছে; Native বেকএণ্ডত ষ্ট্ৰাক্টাৰ-এৰে কণা-ফেজ, NEON / AVX2 দিৱালোক চিত্ৰ আৰু শাখাহীন আলোক-বিন্দু এলিয়াছিং সক্ৰিয় কৰা হৈছে
- নিৰ্দেশনা-স্থানাংক নিৰ্ণয়（`targets`） আৰু ক্লিক প্ৰমাণীকৰণ（`verify`）-ত কেৱল BLAKE3 আৰু WyRand স্থিতি গণনা জড়িত, পিক্সেল বাফাৰ এনক'ড বা ডিক'ড কৰাৰ প্ৰয়োজন নাই
- একে কনফিগাৰেচন, ছল্ট আৰু ছিডৰ তলত Wasm-GC আৰু Native-এ স্থানাংক-সম্পৰ্কেসম্পৰ্কে একে হিট-স্থান উৎপন্ন কৰে
