Krahasim i përftueshmërisë së leximit/shkrimit dhe të paketimit të `@buf.ByteBuf`, `@buf.ReadBuf` dhe `@buffer.Buffer` të bibliotekës standarde zyrtare të MoonBit (`moonbitlang/core/buffer`), bazuar në Apple M2 Max (ARM64 / macOS) dhe AMD Ryzen AI Max+ 395 (x86_64 / Linux), nën objektivat Native dhe Wasm-GC release:

![Krahasimi i përftueshmërisë së buf-it të MoonBit me buffer-in e bibliotekës standarde](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` dhe `push_u64_le_4k`: Shkrim i vazhdueshëm i numrave të plotë little-endian, për të verifikuar strategjinë e zgjerimit të një vargu të vetëm dhe kostot e shkrimit të paketimit inline të byte-ave
- `push_bytes_64k` dhe `frame_mux_4k`: Shtim i feta të mëdha, si dhe rruga e ripërdorimit të bashkimit të kokës, zëvendësimit me placeholder dhe plotësimit në vend me `patch_uint32_le`
- `push_utf8_4k`: Kanali i shpejtë ASCII kopjon drejtpërdrejt në grupe byte-at e koduara, duke shmangur skanimin karakter pas karakteri dhe zgjerimet e përsëritura
- `find_byte_4k` dhe `find_crlf_4k`: `ReadBuf` përdor maskime paralele të byte-ave brenda fjalës SWAR për të zbuluar ndarësit, duke zvogëluar kontrollin me degëzim për çdo byte
