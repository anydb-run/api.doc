Apple M2 Max（ARM64） এবং AMD Ryzen AI Max+ 395（x86_64）-ভিত্তিক, ডিফল্ট ক্যানভাস আকারে `@captcha`（Native C/SIMD ও Wasm-GC） এবং Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify)-এর জেনারেশন, রেন্ডারিং ও ভেরিফিকেশন থ্রুপুট তুলনা:

![MoonBit captcha ও Rust captcha_verify-এর থ্রুপুট তুলনা](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- সম্পূর্ণ জেনারেশন প্রক্রিয়ায় কণা রেন্ডারিং ও ডাইনামিক WebP এনকোডিংয়ের সময় আলাদাভাবে গণনা করা হয়েছে; Native ব্যাকএন্ডে স্ট্রাকচার-অ্যারে কণা ফেজ, NEON / AVX2 স্কাইলাইট ড্রয়িং এবং ব্রাঞ্চবিহীন লাইটস্পট অ্যালিয়াসিং সক্রিয়
- হিন্ট কোঅর্ডিনেট অনুমান（`targets`） ও ক্লিক ভেরিফিকেশন（`verify`）-এ কেবল BLAKE3 ও WyRand স্টেট গণনা জড়িত; পিক্সেল বাফার এনকোড বা ডিকোড করার প্রয়োজন নেই
- একই কনফিগারেশন, সল্ট ও সিড ব্যবহার করলে Wasm-GC ও Native-এর উৎপন্ন হিট পজিশন কোঅর্ডিনেট-প্রতি-কোঅর্ডিনেটে সামঞ্জস্যপূর্ণ
