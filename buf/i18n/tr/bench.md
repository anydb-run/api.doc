Apple M2 Max (ARM64 / macOS) ve AMD Ryzen AI Max+ 395 (x86_64 / Linux) üzerinde, Native ve Wasm-GC release hedeflerinde `@buf.ByteBuf`, `@buf.ReadBuf` ile MoonBit'in resmi standart kütüphanesi `@buffer.Buffer` (`moonbitlang/core/buffer`) arasındaki okuma/yazma ve kapsülleme iş hacmi karşılaştırması:

![MoonBit buf ile standart kütüphane buffer iş hacmi karşılaştırması](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` ve `push_u64_le_4k`: Little-endian tamsayıların ardışık yazılması; tek bir dizi genişletme stratejisi ile satır içi bayt paketlemesinin yazma ek yükü test edilir
- `push_bytes_64k` ve `frame_mux_4k`: Büyük dilimlerin eklenmesi, ayrıca başlık birleştirme, yer tutucu ve `patch_uint32_le` ile orijinal konuma geri yazma yollarının yeniden kullanımı
- `push_utf8_4k`: ASCII hızlı yolunda, karakter karakter tarama ve tekrarlanan genişletme işlemlerinden kaçınarak kodlama baytlarının doğrudan toplu kopyalanması
- `find_byte_4k` ve `find_crlf_4k`: `ReadBuf`, ayırıcıları paralel olarak tespit etmek için SWAR tabanlı kelime içi bayt maskesi kullanır; bu da bayt bayt dallanma kontrollerini azaltır
