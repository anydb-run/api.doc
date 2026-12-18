# ihash

በAES ዙር ፋንክሽን እና በባለብዙ ንብርብር SIMD ዛፍ መጠምዘዝ ላይ የተመሠረተ፣ ከRust [ihash](https://github.com/u220/ihash) ፕሮቶኮል ጋር የሚስማማ፣ ለተለያዩ የኋላ-ወገን ዒላማዎችም ተመሳሳይ ቢት ውጤት የሚያስገኝ ፈጣን ሃሽ፣ XOF እና ወደ ማንኛውም ቦታ ሊደረስ የሚችል የቁልፍ ፍሰት ላይብረሪ።

ለNative ዒላማዎች ARMv8 Crypto AES እና x86_64 AVX-512 VAES / AES-NI ይጠቀማል (በሩጫ ጊዜ ሙከራ፤ ስካላር ሪተርንም ለሃርድዌር መመሪያ የሌላቸው ፕሮሰሰሮች ወደ ተስማሚ ሁኔታ ይመለሳል)፤ ለWasm ዒላማ SIMD128 VPERM AES ይጠቀማል፤ ለWasm-GC እና JS ዒላማዎች ደግሞ ዜሮ-ሂፕ-አሎኬሽን T-Table AES ይሠራል። የተለያዩ ስፋት ያላቸውን ማጠቃለያዎች፣ የ`Hasher` እየተጨመረ የሚሠራ ሃሽ፣ እንዲሁም `seek` እና `fork` የሚደግፉ የ`Stream` የቁልፍ ፍሰት አንባቢዎችን ይሰጣል።

## የአጠቃቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/ihash",
}
```

የተለያዩ ቢት ስፋት ያላቸውን ማጠቃለያዎች አሰሉ፣ እየተጨመረ ደርሱ እና ወሳኝ የሆነ የቁልፍ ፍሰት ያመነጩ፦

```moonbit
// በአንድ ጊዜ 64-ቢት እና 256-ቢት ማጠቃለያዎችን አሰሉ
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// የተለያዩ ስካላሮችን እና የባይት ስሌቶችን በፍሰት መልኩ እየተጨመረ ያስገቡ
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// ወደ ማንኛውም ቦታ በዘፈቀደ ሊደረስ (seek) እና ሊከፋፈል (fork) የሚችል የቁልፍ ፍሰት ፈጠሩ
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## የመገናኛ ገጽታዎች መግለጫ

### ማጠቃለያ ስሌት

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`፦ ዜሮ-ኮፒ `BytesView`ን የሚቀበሉና ምርጫዊ `seed`ን የሚጠይቁ ሲሆን፣ የተለያዩ ስፋት ያላቸውን little-endian ማጠቃለያዎች ያሰላሉ
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`፦ ለ`FixedArray[Byte]` የተዘጋጀ ዜሮ-ኮፒ የማጠቃለያ መገናኛ ገጽታዎች

### እየተጨመረ መግባት እና ፍሰታዊ ቁልፍ

- `Hasher`፦ `Hasher(seed?)`፣ `reset()`፣ `write_byte`፣ `write_uint16`፣ `write_uint32`፣ `write_uint64`፣ `write_uint128`፣ `update(view)`፣ `finalize`፣ `finalize_uint128`
- `Stream`፦ `Stream(data, seed?)`፣ `from_root(root)`፣ `root()`፣ `position()`፣ `seek(pos)`፣ `fork(label)`፣ `fill(dst, offset?, length?)`፣ `fill_uint64(dst, offset?, length?)`፣ `xor_in_place(buf, offset?, length?)`፣ `next_uint64()`

## የአፈጻጸም ግምገማ

${ ./bench.md }

የግምገማው የሶስት ኮድ እና የስእል ማውጫ ስክሪፕቶችን [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) ላይ ያግኙ።
