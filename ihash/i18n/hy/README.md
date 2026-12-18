# ihash

Բարձրարագ հաշվարկման, XOF և դիրքավորելի բանալիների հոսքի գրադարան՝ հիմնված AES-ի փուլային ֆունկցիաների և բազմաշերտ SIMD ծառաձև ծալքի վրա, որի վարքը համահունչ է Rust [ihash](https://github.com/u220/ihash) արձանագրությանը, իսկ բոլոր հետնաբազմությունների թիրախների ելքային բիթերը համընկնում են։

Native թիրախում օգտագործվում են ARMv8 Crypto AES-ը և x86_64 AVX-512 VAES / AES-NI-ը (բաշխում ռունտայմին, իսկ սկալյար հետընթացը համատեղելի է առանց սարքավորման հրահանգների պրոցեսորների հետ), Wasm թիրախում միացված է SIMD128 VPERM AES-ը, իսկ Wasm-GC և JS թիրախներում աշխատում է առանց կույտի հատկացումների T-Table AES-ը։ Ապահովվում են տարբեր լայնությամբ ամփոփումներ, `Hasher`-ի աստիճանական հաշվարկը և `seek` / `fork` աջակցող `Stream` բանալիների հոսքի կարդացիչներ։

## Օգտագործման օրինակ

`moon.pkg`-ում ներմուծել՝

```moonbit
import {
  "anydb/api/ihash",
}
```

Հաշվարկել տարբեր բիթային լայնությամբ ամփոփումներ, աստիճանական գրում և ստանալ որոշակի բանալիների հոսքեր՝

```moonbit
// Մեկ անգամ հաշվարկել 64-բիթանի և 256-բիթանի ամփոփումներ
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Աստիճանական հոսքային կերպով գրել տարբեր սկալյարներ և բայթերի սլայսներ
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Ստեղծել բանալիների հոսք, որը հնարավոր է պատահականորեն դիրքավորել (seek) և ճյուղավորել (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Միջերեսների նկարագրություն

### Ամփոփման հաշվարկ

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`․ ընդունում են zero-copy `BytesView` և, հարկը լինելիս, `seed`, հաշվարկում են տարբեր լայնությամբ little-endian ամփոփումներ
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`․ `FixedArray[Byte]`-ի համար նախատեսված zero-copy ամփոփման միջերեսներ

### Աստիճանական գրում և հոսքային բանալիներ

- `Hasher`․ `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`․ `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Փորձարկում

${ ./bench.md }

Փորձարկման սկզբնաղբյուրը և գծապատկերների սկրիպտը տեղադրված են [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) հասցեում։
