Apple M2 Max (ARM64 / macOS) və AMD Ryzen AI Max+ 395 (x86_64 / Linux) platformalarında, Native və Wasm-GC release hədəfləri üzrə `@buf.ByteBuf`, `@buf.ReadBuf` və MoonBit-in rəsmi standart kitabxanası `@buffer.Buffer` (`moonbitlang/core/buffer`) arasında oxu-yazma və qablaşdırma məhsuldarlığının müqayisəsi:

![MoonBit buf və standart kitabxananın buffer məhsuldarlığının müqayisəsi](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` və `push_u64_le_4k`: little-endian tam ədədlərin ardıcıl yazılması; tək massiv genişləndirmə strategiyası və daxili bayt paketləməsinin yazma xərci yoxlanılır
- `push_bytes_64k` və `frame_mux_4k`: böyük dilimlərin əlavə edilməsi, eləcə də başlığın birləşdirilməsi, yer saxlama və `patch_uint32_le` vasitəsilə orijinal mövqeyə yenidən yazma yollarının təkrar istifadəsi
- `push_utf8_4k`: ASCII üçün sürətli kanal vasitəsilə kodlaşdırma baytlarının birbaşa toplu surətlənməsi; simvol-simvol skanlama və təkrar genişləndirmənin qarşısı alınır
- `find_byte_4k` və `find_crlf_4k`: `ReadBuf` ayırıcıları paralel aşkarlamaq üçün SWAR əsasında söz daxilində bayt maskalarından istifadə edir, bayt-bayt budaqlı yoxlamaları azaldır
