# buf/bench

ഉയർന്ന പ്രകടനമുള്ള ബൈറ്റ് ബഫറുകളും സീറോ-കോപ്പി സ്കാനിങ്ങിനുള്ള ബെഞ്ച്മാർക്ക് സ്യൂട്ടും; [buf](https://github.com/anydb-run/api/tree/main/buf)ലെ `ByteBuf`-ഉം `ReadBuf`-ഉം സ്റ്റാൻഡേർഡ് ലൈബ്രറിയായ `@buffer.Buffer`, `BytesView`, സ്കെയേലർ പാഴിംഗ് നടപ്പാക്കൽ എന്നിവയുമായി താരതമ്യം ചെയ്യുന്നു.

## പ്രവർത്തന രീതി

Native അല്ലെങ്കിൽ Wasm-GC പരിസ്ഥിതിയിൽ release ബെഞ്ച്മാർക്ക് റൺ ചെയ്യുക:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

ബെഞ്ച്മാർക്ക് സ്ക്രിപ്റ്റ് വഴി റൺ ചെയ്ത് താരതമ്യ ചാർട്ടുകൾ അല്ലെങ്കിൽ ഹോട്ട്‌സ്പോട്ട് പ്രൊഫൈലിംഗ് ഫലങ്ങൾ പുറപ്പെടുവിക്കുക:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## മൂല്യനിർണയ വിഭാഗങ്ങൾ

- `push_u32_le_4k` / `push_u64_le_4k`: ലിറ്റിൽ-എൻഡിയൻ ക്രമത്തിലുള്ള 32-ബിറ്റ്, 64-ബിറ്റ് അൺസൈൻഡ് ഇന്റീജറുകൾ ബാച്ചായി എഴുതുന്നത്
- `push_bytes_64k` / `push_utf8_4k`: വലിയ ബൈറ്റ് സ്ലൈസുകൾ അനുബന്ധിക്കുന്നതും ASCII/UTF-8 സ്ട്രിംഗുകൾ എൻകോഡ് ചെയ്ത് എഴുതുന്നതും
- `frame_mux_4k`: ദൈർഘ്യം പിന്നീട് നിറയ്ക്കൽ (`patch_uint32_le`) ഉള്ള മൾട്ടി-ഫ്രെയിം ബൈനറി പാക്കറ്റ് മൾട്ടിപ്ലക്സ് എഴുത്ത്
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` ഉപയോഗിച്ച് ഓൺ-ബൈറ്റ് (`\n`) ന്യൂലൈൻ (`\r\n`) അതിവേഗ സ്കാനിംഗ്
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` ഉപയോഗിച്ച് ASCII ദശാംശ ഇന്റീജറുകൾ ബാച്ചായി പാഴ്സ് ചെയ്യുന്നത്
