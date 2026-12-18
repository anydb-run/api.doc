# ihash

AES ھالت فۇنكسىيەسى ۋە كۆپ قاتلاملىق SIMD دەرەخسىمان قاتلاشقا ئاساسلانغان يۇقىرى سۈرئەتلىك خاش، XOF ھەمدە ئۆتۈشكە بولىدىغان ئاچقۇچ ئېقىمى كۇتۇپخانىسى؛ ھەرىكىتى Rust [ihash](https://github.com/u220/ihash) پروتوكولىغا ماس كېلىدۇ، ھەر بىر ئارقا تەرەپ نىشانىنىڭ چىقىرىش بىتلىرى بىر خىل.

Native نىشانى ARMv8 Crypto AES ۋە x86_64 AVX-512 VAES / AES-NI نى ئىشلىتىدۇ (ئىجرا ۋاقتىدا تارقىتىلىدۇ، سكالىر تەقلىدىي ھالەت قاتتىق دېتاللىق بۇيرۇقى يوق بىر تەرەپ قىلغۇچلار بىلەن ماسلىشىدۇ)، Wasm نىشانى SIMD128 VPERM AES نى قوزغىتىدۇ، Wasm-GC ۋە JS نىشانلىرى ھېچقانداق يىغما ئايرىلىشى يوق T-Table AES نى ئىجرا قىلىدۇ؛ كۆپ كەڭلىكتىكى خۇلاسىلەرنى، `Hasher` نىڭ قوشۇپ خاشلاش ئىقتىدارىنى ھەمدە `seek` / `fork` نى قوللايدىغان `Stream` ئاچقۇچ ئېقىمى ئوقۇغۇچىسىنى تەمىنلەيدۇ.

## ئىشلىتىش مىسالى

`moon.pkg` غا كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/ihash",
}
```

كۆپ خىل بىت كەڭلىكىدىكى خۇلاسىلەرنى ھېسابلاش، قوشۇپ يېزىش ۋە بەلگىلىك ئاچقۇچ ئېقىمى ھاسىل قىلىش:

```moonbit
// بىر قېتىمدا 64 بىت ۋە 256 بىتلىق خۇلاسىلەرنى ھېسابلاش
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// كۆپ خىل سكالىر سان ۋە بايت تىلىمىنى قوشۇپ ئېقىم شەكلىدە يېزىش
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// تاسادىپىي ئورۇنغا ئۆتۈش (seek) ۋە شاخلىنىش (fork) قىلىشقا بولىدىغان ئاچقۇچ ئېقىمى يارىتىش
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ئارايۈز چۈشەندۈرۈشى

### خۇلاسا ھېسابلاش

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: كۆچۈرۈشسىز `BytesView` نى قوبۇل قىلىدۇ ۋە تاللاش بويىچە `seed` بەلگىلەيدۇ؛ ئوخشاش بولمىغان كەڭلىكتىكى كىچىك ئاخىرقى تەرەپلىك خۇلاسىلەرنى ھېسابلايدۇ
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` غا يۆنىلىدىغان كۆچۈرۈشسىز خۇلاسا ئارايۈزى

### قوشۇپ يېزىش ۋە ئېقىملىق ئاچقۇچ

- `Hasher`: `Hasher(seed?)`، `reset()`، `write_byte`، `write_uint16`، `write_uint32`، `write_uint64`، `write_uint128`، `update(view)`، `finalize`، `finalize_uint128`
- `Stream`: `Stream(data, seed?)`، `from_root(root)`، `root()`، `position()`، `seek(pos)`، `fork(label)`، `fill(dst, offset?, length?)`، `fill_uint64(dst, offset?, length?)`، `xor_in_place(buf, offset?, length?)`، `next_uint64()`

## ئىقتىدار باھالاش

${ ./bench.md }

باھالاش مەنبە كودى ۋە گرافىك سىزىش سىنارىيەسى [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) دا.
