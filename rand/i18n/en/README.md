# rand

A deterministic pseudo-random number generation library driven by an [ihash](https://atomgit.com/anydb/api/tree/main/ihash) AES-CTR key stream, featuring block pre-reading buffering, Lemire unbiased interval sampling, seekable positioning (`seek`), and tree-like branching (`fork`), while implementing the standard library `@random.Source` trait.

On Native targets, zero-copy batch generation via ARMv8 Crypto AES, x86_64 AVX-512 VAES / AES-NI, and `@ihash.Stream::fill_uint64`; compatible with Wasm, Wasm-GC, and JS targets.

## Usage Example

Add to `moon.pkg`:

```moonbit
import {
  "anydb/api/rand",
  "moonbitlang/core/random",
}
```

Generates base random numbers, unbiased intervals, shuffling, branched sub-generators, and integrates with the standard library:

```moonbit
// Initialize a reproducible random number generator from an unsigned seed
let rng = @rand.Rng(seed=42UL)
let v = rng.uint64()
let r = rng.int32_range(-10, 10)
let p = rng.double()

// Unbiased in-place shuffle and random sampling
let items = [1, 2, 3, 4, 5]
rng.shuffle(items)
let picked = rng.choose(items)

// Derive independent sub-generators and randomly seek by offset
let worker_rng = rng.fork(b"worker-0")
worker_rng.seek(256UL)
let raw = worker_rng.fill_bytes(64)

// Pass as a random source to the standard library @random.Rand
let std_rand = @random.Rand(generator=rng)
let n = std_rand.int(limit=100)
```

## API Reference

- `Rng(seed?)` / `Rng::from_bytes(seed)` / `Rng::from_stream(stream)`: Create a generator from an integer seed, a `BytesView` byte sequence, or an existing `@ihash.Stream`
- `uint64()` / `uint32()` / `int64()` / `int32()` / `boolean()` / `float()` / `double()`: Read basic random scalars and uniform floating-point values in `[0.0, 1.0)`
- `uint32_range(bound)` / `uint64_range(bound)` / `int32_range(lo, hi)`: Unbiased interval integers via Lemire's wide-multiplication rejection sampling
- `fill_fixedarray(dst, offset?, length?)` / `fill_bytes(len)`: Sequentially write to or allocate and fill random bytes
- `shuffle(arr)` / `choose(arr)`: Fisher-Yates in-place shuffling and zero-copy random selection based on `ArrayView`
- `fork(label)` / `seek(pos)`: Independent substream derivation with a `BytesView` label and stream-offset repositioning
- `@random.Source` implementation: Can be directly passed to MoonBit's standard library `@random.Rand` for use

## Performance Benchmarks

${ ./bench.md }

Benchmark source code and plotting scripts are available at [rand/bench](https://atomgit.com/anydb/api/tree/main/rand/bench).
