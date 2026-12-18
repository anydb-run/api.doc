# blake3

BLAKE3 cryptographic hash at chunked Merkle subtree verification library, na ang interface at behavior ay sumasadya sa Rust [b3_tree](https://github.com/u220/b3_tree) specification.

Suportado ang one-shot hashing, streaming incremental digest, XOF arbitrary-length extended output, keyed message authentication, context key derivation, per-block sub-hash callback, at streaming chunked merge (`Merger`). Sa Native target, pinagana ang ARMv8 NEON at x86_64 AVX-512F+BW / AVX2 runtime dispatch C extension. Sa Wasm target, pinagana ang SIMD128 parallel compression. Sa Wasm-GC at JS target, gumagana ang zero-allocation scalar register implementation.

## Halimbawa ng Paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Kompyutin ang standard digest, keyed hash, at incremental chunked merge:

```moonbit
// Standard na one-time hash at slice hash
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Keyed authentication at context key derivation
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// One-shot output ng bawat block sub-hash, para sa resuming mula sa breakpoint at chunked verification
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Independent na komputasyon ng sub-hash ng isang data block sa offset, pagkatapos ordered merge upang maibalik ang root hash
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Streaming incremental hash, per-block sub-hash callback, at streaming root merge:

```moonbit
// Standard na streaming write at extended output (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Streaming write at pag-trigger ng sub-hash callback sa bawat block boundary
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Gumamit ng streaming merger upang ma-push ang sub-hash sa tamang uri at maibalik ang root hash
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Paliwanag sa Interface

### Pangunahing Digest at Keyed Mode

- `empty_hash()`: ibabalik ang standard BLAKE3 digest para sa empty input
- `hash(data)`: kompyutin ang standard digest ng `BytesView`
- `hash_xof(data, out_len)`: Bumubuo ng extended-output digest na may tinukoy na haba sa bytes
- `keyed_hash(key, data)`: gumamit ng key upang kompyutin ang BLAKE3-MAC
- `derive_key(context, key_material)`: mag-derive ng key batay sa domain-separated context string
- `hash_uint64_block(m0, ..., m15, block_len)`: i-execute ang zero-allocation compression sa isang block na nasa message register at ibalik ang little-endian na unang 64-bit integer

### Chunked Subtree at Parallel Merge

- `hash_with(data, on_block, block_size?)`: sa power-of-2 block size, i-traverse at i-output ang bawat `(offset, block_len, sub_hash)` at ibalik ang root hash
- `hash_blocks(data, block_size?)`: ibalik ang `(root_hash, block_hashes)` tuple
- `part_hash(offset, is_only, data, block_size?)`: independent na komputasyon ng sub-hash ng isang block na naka-align sa `offset` (kapag ang kabuuang haba ay hindi lampas sa isang block, itinakdang `is_only = true`)
- `merge_root(hashes)`：Isang beses na pagsamahin ng nakaayos na sub-hash ng bawat bloke upang muling muling kunin ang root digest
- `Merger`：`Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()`，streaming na pampataas na pag-merge ng sub-hash

### Streaming Incremental Computation at mga Constant

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`：Pagbuo ng iba't ibang uri ng streaming na hasher
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：Pampataas na pagdagdag ng `BytesView` na datos, pagkuha ng digest o pag-reset ng status
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：Standard na konstante ng haba
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`, may `message()` na method

## Pagsusuri sa Performance

${ ./bench.md }

Para sa source code ng pagsusuri at mga script sa paggawa ng grafiko, tingnan ang [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
