# blake3

BLAKE3 cryptographic hash and chunked Merkle subtree verification library, with interface and behavior compatible with the Rust [b3_tree](https://github.com/u220/b3_tree) specification.

Supports one-shot hashing, streaming incremental digest, XOF arbitrary-length extended output, keyed message authentication, context key derivation, per-block subhash callbacks, and streaming chunk merging (`Merger`). On the Native target, enables ARMv8 NEON and x86_64 AVX-512F+BW / AVX2 runtime-dispatched C extensions; on the Wasm target, enables SIMD128 parallel compression; on Wasm-GC and JS targets, runs a zero-allocation scalar register implementation.

## Usage Examples

Import it in `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Compute standard digest, keyed hash, and chunked incremental merge:

```moonbit
// Standard one-shot hashing and slice hashing
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Keyed authentication and context-based key derivation
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Output per-block sub-hashes in one shot, for resumable transfer and chunk verification
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Independently compute the sub-hash of a single data block at a given offset, then merge in order to reconstruct the root hash
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Streaming incremental hashing, per-block subhash callbacks, and streaming root merge:

```moonbit
// Standard streaming writes and extendable output (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Write in streaming mode and trigger subhash callbacks at block boundaries
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Use the streaming merger to push subhashes in order to reconstruct the root hash
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## API Reference

### Basic Digests and Keyed Modes

- `empty_hash()`: Returns the standard BLAKE3 digest for empty input
- `hash(data)`: Computes the standard digest of a `BytesView`
- `hash_xof(data, out_len)`: Generates an extendable-output digest of the specified length in bytes
- `keyed_hash(key, data)`: Computes BLAKE3-MAC using a key
- `derive_key(context, key_material)`: Derives a key from a domain-separation context string
- `hash_uint64_block(m0, ..., m15, block_len)`: performs zero-allocation compression on a single block loaded into message registers and returns the first 64 bits as a little-endian integer

### Chunked Subtree and Parallel Merging

- `hash_with(data, on_block, block_size?)`: iterates over data in power-of-two block sizes, outputting `(offset, block_len, sub_hash)` per block, and returns the root hash
- `hash_blocks(data, block_size?)`: Returns a `(root_hash, block_hashes)` tuple
- `part_hash(offset, is_only, data, block_size?)`: Independently computes the sub-hash of a single block of data at the `offset`-aligned position (set `is_only = true` when the total length does not exceed a single block)
- `merge_root(hashes)`: merges ordered per-block subhashes in one shot to reconstruct the root digest
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — streaming incremental subhash merger

### Streaming Incremental Computation and Constants

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: Constructs various streaming hashers
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: incrementally append `BytesView` data, extract the digest, or reset state
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: standard length constants
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, providing a `message()` method

## Performance Evaluation

${ ./bench.md }

See [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) for benchmark source code and plotting scripts.
