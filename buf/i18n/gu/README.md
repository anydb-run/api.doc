# buf

શૂન્ય-કૉપિ વિસ્તાર્ય બાઇટ બૂફર, સ્લાઇડિંગ સ્ટ્રીમિંગ રિડ બૂફર અને બિગ-એન્ડિયન/લિટલ-એન્ડિયન પૂર્ણાંક વાંચન-લેખન લાઇબ્રેરી, જે Native, Wasm-GC, Wasm અને JS ટાર્ગેટ્સનું એકસાથે સમર્થન કરે છે.

નીચ્ચ-સ્તર સીધી સંગ્રહ તરીકે `FixedArray[Byte]` ની વાપરણી, લેખન પાસે `ByteBuf` ઇનલાઇન પૂર્ણાંક લેખન અને ઓન-સ્પોટ પાચિંગ પ્રદાન કરે છે, જ્યારે વાંચન પાસે `ReadBuf` અંતરાલિત રેખીય સમયવાળું સ્લાઇડિંગ વિન્ડો અને શૂન્ય-કૉપિ પૂર્ણાંક, ASCII, UTF-8 તથા લાઇન-વિભાજક શોધ પ્રદાન કરે છે, અને ઓરવાટા સમયે સૂકવો મેમરી પાછી આપે છે.

## ઉપયોગના ઉદાહરણ

`moon.pkg` માં આયાત કરો:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` વાપરી બાઇનરી સંદેશ એસેમ્બલ કરો અને લંબાઈ બેકફિલ કરો, `ReadBuf` વાપરી ડેટા પેકેટનું સ્ટ્રિમિંગ પાર્સિંગ કરો:

```moonbit
// ક્ષમતા સૂચન પ્રમાણે લેખન બૂફર બનાવો; ક્રમવાર ઓળખક, સ્થાનધારી લંબાઈ અને પેલોડ લેખો
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// સ્લાઇડિંગ રિડ બૂફર વાપરી ક્રમવાર ફીલ્ડ અને લાઇન-વિભાજક વાંચો
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## ઇન્ટરફેસ વર્ણન

### લેખન બૂફર

- `ByteBuf(capacity?)`: વૈકલ્પિક પ્રારંભિક ક્ષમતા પ્રમાણે લેખન બૂફર બનાવો
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: લેખાયેલા બાઇટ્સની સંખ્યા, નીચ્ચ-સ્તર ક્ષમતા અને `FixedArray[Byte]` પૂછપૂછ
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: બૂફર પુનઃવાપરો, લંબાઈ સમાધાન કરો અથવા ઓરવાટામાં સૂકવો
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: એકલ બાઇટ, સ્થિર-લંબાઈ ક્રેય સેગમેન્ટ, `BytesView`, UTF-8 ટેક્સ્ટ અને શૂન્ય-અસંપાદિત દશંક પૂર્ણાંક ઉમેરો
- `utf8_byte_length(text)`: `write_string_utf8` બાઇટ્સ સાથે સુસંગત UTF-8 લંબાઈનું શૂન્ય-અસંપાદિત ગણતરી
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: લિટલ-એન્ડિયન પૂર્ણાંક ઉમેરવું અને ઓન-સ્પોટ પાચિંગ
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: બિગ-એન્ડિયન પૂર્ણાંક ઉમેરવું અને ઓન-સ્પોટ પાચિંગ
- `view()` / `to_bytes()`: લેખાયેલા અવધિનું શૂન્ય-કૉપિ `BytesView` પાછું લાવો અથવા અપરિવર્તનીય `Bytes` નિકાસ કરો

### સ્લાઇડિંગ રિડ બૂફર

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: નિવાસી ક્ષમતા અને ઓરવાટા રિકવરી ઓરડેટ સાથે સ્ટ્રીમિંગ રિડ બૂફર બનાવો
- `push(chunk)` / `consume(n)` / `clear()`: ચંક ઉમેરો, કન્ઝ્યુમિંગ વિન્ડો આગળ ધપાવો, અને ઓવરલિમિટ પછી કન્ઝ્યુમિંગ શૂન્ય થાય એમ નિવાસી ક્ષમતા સુધી સૂકવો
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: અપઘાંશિત વિન્ડો પૂછપૂછ, સૂચક-આધારિત વાંચન, શૂન્ય-કૉપિ વ્યૂ સ્લાઇસ અને બાઇટ એક્સ્ટ્રેક્શન
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: કૉપિ-રહિત બિગ-એન્ડિયન અને લિટલ-એન્ડિયન પૂર્ણાંક વાંચન
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-આધારિત શૂન્ય-અસંપાદિત ચિહ્નિત દશંક ASCII પૂર્ણાંક પાર્સિંગ અને ઓવરફ્લો ચકાસણી
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: શૂન્ય-કૉપિ ASCII પરાચક્ષ, કેસ-એનાભાવસિદ્ધ તુલના અને સ્ટ્રિંગ ડિકોડિંગ
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: એકલ બાઇટ, CRLF અને ખાલી લાઇન વિભાજક સ્થાન શોધો

### સ્થિર બૂફર અને ટેક્સ્ટ-બાઇટ રૂપાંતર ટૂળ

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` ની સ્પષ્ટ કરેલી ઓફસેટ પર પૂર્ણાંક વાંચો
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` માટે લિટલ-એન્ડિયન સીધું વાંચન-લેખન
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 બાઇટ્સ અને સિંગલ-બાઇટ JS સ્ટ્રિંગ વચ્ચે દ્વિદિશ રૂપાંતર

## પ્રદર્શન મૂલ્યાંકન

${ ./bench.md }

પરામર્શ સ્રોતકોડ અને ચિત્ર સ્ક્રિપ્ટ [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) માં જુઓ.
