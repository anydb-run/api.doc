# ihash

Leabharlann ardluas do chomharthaíocht, XOF agus sruthanna eochair le suíomhú, bunaithe ar fheidhmeanna rothlaigh AES agus ar fhillte crann SIMD ilchiseal; tá an t-éadolas comhoiriúnach le prótacal Rust [ihash](https://github.com/u220/ihash), agus tá na bitanna aschuir comhionann thar gach cinn de na spriocanna tacaíochta.

I gcás spriocanna Native, úsáidtear ARMv8 Crypto AES agus x86_64 AVX-512 VAES / AES-NI (dáilte ag am rite, le filleadh scálaithe atá comhoiriúnach do phróiseálaithe gan treoracha crua-earraí); i gcás Wasm, gníomhchannaíonn sé AES le SIMD128 VPERM; i gcás spriocanna Wasm-GC agus JS, ritear AES T-Table gan aon leithdháileadh stac; soláthraítear achoimrí ar leitheadanna éagsúla, comharthaíocht chomhiomlánaithe le `Hasher`, agus léitheoirí srutha eochair `Stream` a ghlacann le `seek` / `fork`.

## Samplaí úsáide

I gcás é a chur isteach i `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Ríomh achoimrí ar leitheadanna bit éagsúla, scríobh isteach go comhiomlánaithe, agus díorthaigh sruthanna eochair chinnte:

```moonbit
// Ríomh achoimrí 64-bit agus 256-bit in aon thacar amháin
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Scríobh isteach go sruthaitheach agus go comhiomlánaithe roinnt scálaithe agus sleamhnáin baithe
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Cruthaigh sruth eochair a ghlacann le suíomh randamach (seek) agus le scaradh (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Míniú ar an gcomhéadan

### Ríomh achoimre

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: glacann siad le `BytesView` gan chóipeáil agus, roghnach, le `seed`, chun achoimrí beag-end ar leitheadanna éagsúla a ríomh
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: comhéadan achoimre gan chóipeáil do `FixedArray[Byte]`

### Scríobh isteach comhiomlánaithe agus eochraí sruthaithe

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Meastóireacht ar fheidhmíocht

${ ./bench.md }

Is féidir foinse na meastóireachta agus an script tarraingtheachta a fháil in [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
