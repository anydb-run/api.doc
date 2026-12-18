Apple M2 Max (ARM64 / macOS) ও AMD Ryzen AI Max+ 395 (x86_64 / Linux) ভিত্তিতে Native ও Wasm-GC release টার্গেটে `@buf.ByteBuf`, `@buf.ReadBuf` এবং MoonBit অফিসিয়াল স্ট্যান্ডার্ড লাইব্রেরির `@buffer.Buffer` (`moonbitlang/core/buffer`) এর রিড-রাইট ও এনক্যাপসুলেশন থ্রুপুটের তুলনা:

![MoonBit buf ও স্ট্যান্ডার্ড লাইব্রেরির buffer থ্রুপুট তুলনা](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` ও `push_u64_le_4k`: লিটল-এন্ডিয়ান পূর্ণসংখ্যা ধারাবাহিকভাবে লেখা, একক অ্যারে সম্প্রসারণ কৌশল ও ইনলাইন বাইট প্যাকিংয়ের রাইট ওভারহেড পরীক্ষা
- `push_bytes_64k` ও `frame_mux_4k`: বড় স্লাইস অ্যাডিশন, হেডার সংযোগ, প্লেসহোল্ডার ও ইন-প্লেস রিফিলে `patch_uint32_le` পুনঃব্যবহার পথ কভার করা
- `push_utf8_4k`: ASCII ফাস্ট-পথে কোডিং বাইট সরাসরি ব্যাচ কপি, অক্ষর-প্রতি স্ক্যান ও বারবার সম্প্রসারণ এড়ানো
- `find_byte_4k` ও `find_crlf_4k`: `ReadBuf` SWAR ওয়ার্ড-অভ্যন্তরীণ বাইট মাস্কিং দিয়ে পৃথককারকগুলো সমান্তরালভাবে শনাক্ত করে, বাইট-প্রতি শাখা-নির্ণয় কমানো
