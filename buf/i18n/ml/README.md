# buf

സീറോ-കോപ്പി സ്കെയിലബിൾ ബൈറ്റ് ബഫർ, സ്ലൈഡിങ് സ്ട്രീമിങ് റീഡ് ബഫർ, ബിഗ്/ലിറ്റിൾ-എൻഡിയൻ പൂർണ്ണസംഖ്യാ വായന-എഴുത്ത് ലൈബ്രറി; Native, Wasm-GC, Wasm, JS എന്നീ ടാർഗെറ്റുകൾ ഒരേസമയം പിന്തുണയ്ക്കുന്നു.

`FixedArray[Byte]` ഉപയോഗിച്ചുള്ള അടിത്തട്ടിലെ തുടർച്ചയായ സ്റ്റോറേജ്; എഴുത്ത് വശത്തെ `ByteBuf` ഇൻലൈൻ പൂർണ്ണസംഖ്യാ എഴുത്തും ഒറിജിനൽ പൊസിഷനിൽ പാച്ച് ചെയ്യലും നൽകുന്നു; വായനാ വശത്തെ `ReadBuf` ശരാശരി രേഖീയ സമയത്തിലുള്ള സ്ലൈഡിങ് വിൻഡോയും സീറോ-കോപ്പി പൂർണ്ണസംഖ്യാ, ASCII, UTF-8, വരി-വിഭജക തിരച്ചിലുകളും നൽകുന്നു, ഇഡിൽ ഫോൾബാക്കിൽ മെമ്മറി ചുരുക്കി തിരികെ നൽകുന്നു.

## ഉപയോഗ ഉദാഹരണം

`moon.pkg`-ൽ ഇത് ഇംപോർട്ട് ചെയ്യുക:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` ഉപയോഗിച്ച് ബൈനറി സന്ദേശം ഒരുക്കി ദൈർഘ്യം പാച്ച് ചെയ്യുക; `ReadBuf` ഉപയോഗിച്ച് പാക്കറ്റ് ഡാറ്റ സ്ട്രീമിങ് രീതിയിൽ പാർസ് ചെയ്യുക:

```moonbit
// കapasിറ്റി ഹിന്ത് അനുസരിച്ച് എഴുത്ത് ബഫർ സൃഷ്ടിച്ച്, ഐഡന്റിഫയർ, പ്ലേസ്‌ഹോൾഡർ ദൈർഘ്യം, പേലോഡ് എന്നിവ ക്രമത്തിൽ എഴുതുക
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// സ്ലൈഡിങ് റീഡ് ബഫർ ഉപയോഗിച്ച് ഫീൽഡുകളും വരി-വിഭജകങ്ങളും ക്രമേണ വായിക്കുക
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ഇന്റർഫേസ് വിശദീകരണം

### എഴുത്ത് ബഫർ

- `ByteBuf(capacity?)`: ഐച്ഛിക പ്രാരംഭ കapasിറ്റിയോടെ എഴുത്ത് ബഫർ സൃഷ്ടിക്കുന്നു
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: എഴുതിയ ബൈറ്റ് എണ്ണം, അടിത്തട്ടിലെ കapasിറ്റി, `FixedArray[Byte]` എന്നിവ പരിശോധിക്കുന്നു
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: ബഫർ പുനർ:ഉപയോഗിക്കുക, ദൈർഘ്യം ക്രമീകരിക്കുക, അല്ലെങ്കിൽ ഇഡിൽ സമയത്ത് കapasിറ്റി ചുരുക്കുക
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: ഒറ്റ ബൈറ്റ്, ഫിക്സ്ഡ്-ലെങ്ത് ആറേ ന്റ്റ് ഫ്രാഗ്മെന്റ്, `BytesView`, UTF-8 ടെക്സ്റ്റ്, സീറോ-അലോക്കേഷൻ ഡെസിമൽ പൂർണ്ണസംഖ്യ എന്നിവ ചേർക്കുന്നു
- `utf8_byte_length(text)`: `write_string_utf8` എഴുതുന്ന ബൈറ്റ് എണ്ണത്തിന് തുല്യമായ UTF-8 ദൈർഘ്യം സീറോ-അലോക്കേഷനിൽ കണക്കാക്കുന്നു
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: ലിറ്റിൾ-എൻഡിയൻ പൂർണ്ണസംഖ്യകൾ ചേർക്കുകയും ഒറിജിനൽ പൊസിഷനിൽ പാച്ച് ചെയ്യുകയും ചെയ്യുന്നു
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: ബിഗ്-എൻഡിയൻ പൂർണ്ണസംഖ്യകൾ ചേർക്കുകയും ഒറിജിനൽ പൊസിഷനിൽ പാച്ച് ചെയ്യുകയും ചെയ്യുന്നു
- `view()` / `to_bytes()`: എഴുതിയ ഇടവേവിലെ സീറോ-കോപ്പി `BytesView` തിരികെ നൽകുകയോ ടേബിൾ `Bytes` എക്സ്പോർട്ട് ചെയ്യുകയോ ചെയ്യുന്നു

### സ്ലൈഡിങ് റീഡ് ബഫർ

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: സ്ഥിര കapasിറ്റിയും ഇഡിൽ റീകോവറി പരിധിയുമുള്ള സ്ട്രീമിങ് റീഡ് ബഫർ സൃഷ്ടിക്കുന്നു
- `push(chunk)` / `consume(n)` / `clear()`: ഫ്രാഗ്മെന്റുകൾ ചേർക്കുക, കൺസ്യൂം വിൻഡോ മുന്നോട്ട് നീക്കുക; പരിധി കടന്നു കൺസ്യൂം സീറോ ആകുമ്പോൾ കapasിറ്റി ചുരുക്കി സ്ഥിര കapasിറ്റിയിലേക്ക് തിരിച്ചുവരുക
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: വായിക്കാത്ത വിൻഡോ പരിശോധിക്കുക, ഇൻഡെക്സ്-അടിസ്ഥാനമാക്കിയുള്ള വായന, സീറോ-കോപ്പി വ്യൂ സ്ലൈസ്, ബൈറ്റ് എക്സ്ട്രാക്ഷൻ എന്നിവ പിന്തുണയ്ക്കുന്നു
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: കോപ്പി ഇല്ലാത്ത ബിഗ്-എൻഡിയൻ, ലിറ്റിൾ-എൻഡിയൻ പൂർണ്ണസംഖ്യാ വായന
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR അടിസ്ഥാനമായ സീറോ-അലോക്കേഷൻ സൈൻഡ് ഡെസിമൽ ASCII പൂർണ്ണസംഖ്യാ പാർസിങ്ങും ഓവർഫ്ലോ പരിശോധനയും
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: സീറോ-കോപ്പി ASCII പരിശോധന, കേസ്-ഇഗ്നോർഡ് കോംപേരിസൺ, സ്ട്രിങ്ങ് ഡീകോഡിംഗ്
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: ഒറ്റ ബൈറ്റ്, CRLF, ഒഴിഞ്ഞ വരി വിഭജക സ്ഥാനങ്ങൾ തിരയുന്നു

### ഫിക്സ്ഡ് ബഫറുകളും ടെക്സ്റ്റ്-ബൈറ്റ് പരിവർത്തന ഉപകരണങ്ങളും

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView`-ലെ നിർദിഷ്ട ഓഫ്‌സെറ്റിൽ നിന്ന് പൂർണ്ണസംഖ്യകൾ വായിക്കുന്നു
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` ലക്ഷ്യമിട്ടുള്ള ലിറ്റിൾ-എൻഡിയൻ നേരിട്ടുള്ള വായന-എഴുത്ത്
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 ബൈറ്റുകളും ടൂൾ-ബൈറ്റ് JS സ്ട്രിങ്ങുകളും തമ്മിലുള്ള ദ്വിദിശാ പരിവർത്തനം

## പ്രകടന മൂല്യനിർണയം

${ ./bench.md }

മൂല്യനിർണയ സോഴ്‌സ് കോഡും ഡ്രോയിംഗ് സ്ക്രിപ്റ്റുകളും [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)-ൽ കാണാം.
