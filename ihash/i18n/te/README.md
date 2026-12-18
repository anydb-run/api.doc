# ihash

AES రౌండ్ ఫంక్షన్‌లు మరియు బహుళ-స్థాయి SIMD ట్రీ-ఫోల్డింగ్‌పై ఆధారపడిన అధిక-వేగ హ్యాషింగ్, XOF మరియు జంప్-సాధ్య కీ-స్ట్రీమ్ లైబ్రరీ. Rust [ihash](https://github.com/u220/ihash) ప్రోటోకాల్‌తో ప్రవర్తన సరిపోలి ఉంది; ప్రతి బ్యాకెండ్ లక్ష్యంలో అవుట్‌పుట్ బిట్‌లు ఏకరూపంగా ఉంటాయి.

Native లక్ష్యాలు ARMv8 Crypto AES మరియు x86_64 AVX-512 VAES / AES-NI‌ను ఉపయోగిస్తాయి (రన్‌టైమ్ విభజన; హార్డ్‌వేర్ నిర్దేశాలు లేని ప్రాసెసర్‌లకు స్కేలర్ రిట్రీట్ అనుకూలత). Wasm లక్ష్యాలు SIMD128 VPERM AES‌ను సక్రియం చేస్తాయి; Wasm-GC మరియు JS లక్ష్యాలు జీరో-హీప్-అల్లోకేషన్ T-Table AES‌ను నడుపుతాయి. వివిధ వెడల్పుల సారాంశాలు, `Hasher` ఇన్‌క్రీమెంటల్ హ్యాషింగ్, `seek` / `fork` మద్దతుతో కూడిన `Stream` కీ-స్ట్రీమ్ రీడర్‌లను అందిస్తుంది.

## ఉపయోగ ఉదాహరణ

`moon.pkg`లో ఇంట్రోడ్యూస్ చేయండి:

```moonbit
import {
  "anydb/api/ihash",
}
```

వివిధ బిట్-వెడల్పుల సారాంశాలను గణించడం, ఇన్‌క్రీమెంటల్ రైటింగ్ మరియు నిర్ణయాత్మక కీ-స్ట్రీమ్ ఉత్పత్తి:

```moonbit
// ఒకేసారి 64-బిట్ మరియు 256-బిట్ సారాంశాలను గణించడం
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// వివిధ స్కేలర్‌లు మరియు బైట్ స్లైస్‌లను ఇన్‌క్రీమెంటల్ స్ట్రీమ్‌గా రాయడం
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// యాదృచ్ఛిక పొజిషనింగ్ (seek) మరియు బ్రాంచ్ (fork) సాధ్యమయ్యే కీ-స్ట్రీమ్‌ను సృష్టించడం
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ఇంటర్‌ఫేస్ వివరణ

### సారాంశ గణన

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: జీరో-కాపీ `BytesView`ను స్వీకరించి ఐచ్ఛికంగా `seed`ని నిర్దేశించి, వివిధ వెడల్పుల లిటిల్-ఎండియన్ సారాంశాలను గణిస్తుంది
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]`కి సంబంధించిన జీరో-కాపీ సారాంశ ఇంటర్‌ఫేస్‌లు

### ఇన్‌క్రీమెంటల్ రైటింగ్ మరియు స్ట్రీమ్ కీలు

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## పనితీరు మూల్యాంకనం

${ ./bench.md }

మూల్యాంకన మూల కోడ్ మరియు ప్లాటింగ్ స్క్రిప్ట్‌లు [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)లో ఉన్నాయి.
