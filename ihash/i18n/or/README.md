# ihash

AES ରାଉଣ୍ଡ ଫଙ୍କସନ୍ ଏବଂ ବହୁସ୍ତରୀୟ SIMD ଟ୍ରି-ଫୋଲ୍ଡିଂ ଉପରେ ଆଧାରିତ ଦ୍ରୁତ ହ୍ୟାଶ୍, XOF ଏବଂ ଜମ୍ପ୍-କ୍ଷମ କୀ-ଷ୍ଟ୍ରିମ୍ ଲାଇବ୍ରେରି, Rust [ihash](https://github.com/u220/ihash) ପ୍ରୋଟୋକଲ୍ ସହ ଆଚରଣଗତ ସଙ୍ଗତି ରଖେ, ସମସ୍ତ ବ୍ୟାକଏଣ୍ଡ ଲକ୍ଷ୍ୟର ଆଉଟପୁଟ୍ ବିଟ୍ ସମାନ।

Native ଲକ୍ଷ୍ୟ ARMv8 Crypto AES ଏବଂ x86_64 AVX-512 VAES / AES-NI ବ୍ୟବହାର କରେ (ରନ୍‌ଟାଇମ୍‌ରେ ବଣ୍ଟନ, ସ୍କେଲାର୍ ଫଲ୍‌ବ୍ୟାକ୍ ହାର୍ଡୱେର୍ ନିର୍ଦ୍ଦେଶବିହୀନ ପ୍ରୋସେସର୍‌ ସହ ସଙ୍ଗତ), Wasm ଲକ୍ଷ୍ୟ SIMD128 VPERM AES ସକ୍ରିୟ କରେ, Wasm-GC ଓ JS ଲକ୍ଷ୍ୟ ଶୂନ୍ୟ-ହିପ୍ ଆଲୋକେସନ୍ T-Table AES ଚଳାଏ, ଏବଂ ବହୁ-ପ୍ରସ୍ଥର ସାରାଂଶ, `Hasher` ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ହ୍ୟାଶିଂ ଓ `seek` / `fork` ସମର୍ଥନଯୁକ୍ତ `Stream` କୀ-ଷ୍ଟ୍ରିମ୍ ରିଡର୍ ପ୍ରଦାନ କରେ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ ଆମଦାନି କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/ihash",
}
```

ବିଭିନ୍ନ ବିଟ୍-ପ୍ରସ୍ଥର ସାରାଂଶ ଗଣନା କରନ୍ତୁ, ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ଲେଖନ କରନ୍ତୁ ଏବଂ ନିର୍ଦ୍ଧାରିତ କୀ-ଷ୍ଟ୍ରିମ୍ ତିଆରି କରନ୍ତୁ:

```moonbit
// ଏକକଥାରେ 64-ବିଟ୍ ଓ 256-ବିଟ୍ ସାରାଂଶ ଗଣନା
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// ବିଭିନ୍ନ ସ୍କେଲାର୍ ଓ ବାଇଟ୍ ସ୍ଲାଇସ୍‌କୁ ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ଷ୍ଟ୍ରିମ୍ ଭାବେ ଲେଖନ୍ତୁ
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// ଯାଦୃଚ୍ଛିକ ସ୍ଥାନାନ୍ୱିତ (seek) ଓ ଶାଖା (fork) କରିହେବା କୀ-ଷ୍ଟ୍ରିମ୍ ସୃଷ୍ଟି କରନ୍ତୁ
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

### ସାରାଂଶ ଗଣନା

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: ଜିରୋ-କପି `BytesView` ଗ୍ରହଣ କରେ ଏବଂ ବୈକଳ୍ପିକ ଭାବେ `seed` ନିର୍ଦ୍ଦିଷ୍ଟ କରି ବିଭିନ୍ନ-ପ୍ରସ୍ଥର ଲିଟିଲ୍-ଏଣ୍ଡିଆନ୍ ସାରାଂଶ ଗଣନା କରେ
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` ପାଇଁ ଜିରୋ-କପି ସାରାଂଶ ଇଣ୍ଟରଫେସ୍

### ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ଲେଖନ ଓ ଷ୍ଟ୍ରିମ୍ କୀ

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## କାର୍ଯ୍ୟଦକ୍ଷତା ମୂଲ୍ୟାୟନ

${ ./bench.md }

ମୂଲ୍ୟାୟନ ସୋର୍ସ କୋଡ୍ ଓ ଚାର୍ଟ ସ୍କ୍ରିପ୍ଟ [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) ରେ ଦେଖନ୍ତୁ।
