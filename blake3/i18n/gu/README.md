# blake3

BLAKE3 ક્રિપ્ટોગ્રાફિક હેશ અને બ્લોક-વિભાજિત Merkle ઉપવૃક્ષ ચકાસણી લાઇબ્રેરી, જેનું ઇન્ટરફેસ અને વર્તન Rust [b3_tree](https://github.com/u220/b3_tree) સ્પેસિફિકેશન સાથે સુસંગત છે.

એક-વખતી હેશ, સ્ટ્રીમિંગ ઇન્ક્રિમેન્ટલ ડાઇજેસ્ટ, XOF મનપસંદ લંબાઈનું વિસ્તૃત આઉટપુટ, કી-આધારિત સંદેશ પ્રમાણીકરણ, કોન્ટેક્સ્ટ-કી નિષ્પત્તિ, દરેક બ્લોકના ઉપ-હેશ કૉલબેક અને સ્ટ્રીમિંગ બ્લોક-મર્જિંગ (`Merger`) સમર્થિત; Native ટાર્ગેટ પર ARMv8 NEON અને x86_64 AVX-512F+BW / AVX2 રનટાઈમ ડિસ્પેચ C એક્સ્ટેન્શન સક્રિય, Wasm ટાર્ગેટ પર SIMD128 સમાંતર કમ્પ્રેશન સક્રિય, Wasm-GC અને JS ટાર્ગેટ પર શૂન્ય-એલોકેશન સ્કેલર રજિસ્ટર અમલીકરણ ચાલે છે.

## ઉપયોગના ઉદાહરણો

`moon.pkg` માં ઇમ્પોર્ટ કરો:

```moonbit
import {
  "anydb/api/blake3",
}
```

માનક ડાઇજેસ્ટ, કી-હેશ અને બ્લોક-વિભાજિત ઇન્ક્રિમેન્ટલ મર્જિંગની ગણતરી કરો:

```moonbit
// માનક વન-શોટ હેશ અને સ્લાઇસ હેશ
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// કી ઓળખ અને કન્ટેક્સ્ટ કી વ્યુત્પત્તિ
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// દરેક બ્લોકના ઉપ-હેશ એક-વખતે આઉટપુટ કરે છે, બ્રેકપોઈન્ટ-રિયુમિન અને બ્લોક ચકાસણી માટે
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ઑફસેટ પરના એકલ ડેટા બ્લોકના ઉપ-હેશની સ્વતંત્ર ગણતરી કરો, પછી ક્રમવાળા મર્જથી રૂટ હેશ પુનઃસ્થાપિત કરો
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

સ્ટ્રીમિંગ ઇન્ક્રિમેન્ટલ હેશ, દરેક બ્લોકના ઉપ-હેશ કૉલબેક અને સ્ટ્રીમિંગ રૂટ મર્જિંગ:

```moonbit
// માનક સ્ટ્રીમિંગ લેખન અને વિસ્તૃત આઉટપુટ (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// સ્ટ્રીમમાં લખો અને બ્લોક-સીમા પર ઉપ-હેશ કૉલબેક ટ્રિગર કરો
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// સ્ટ્રીમિંગ મર્જરનો ઉપયોગ કરી ઉપ-હેશ ક્રમવાળા પૂશેથી રૂટ હેશ પુનઃસ્થાપિત કરો
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ઇન્ટરફેસ વર્ણન

### મૂળભૂત ડાઇજેસ્ટ અને કી મોડ

- `empty_hash()`: ખાલી ઇનપુટને અનુરૂપ માનક BLAKE3 ડાઇજેસ્ટ પાછો આપે છે
- `hash(data)`: `BytesView` નો માનક ડાઇજેસ્ટ ગણે છે
- `hash_xof(data, out_len)`: નિર્દિષ્ટ બાઇટ લંબાઈનો વિસ્તારણીય આઉટપુટ ડાઇજેસ્ટ ઉત્પન્ન કરે છે
- `keyed_hash(key, data)`: કીનો ઉપયોગ કરી BLAKE3-MAC ગણે છે
- `derive_key(context, key_material)`: ડોમેન-સેપરેશન કોન્ટેક્સ્ટ સ્ટ્રિંગ પરથી કી નિષ્પન્ન કરે છે
- `hash_uint64_block(m0, ..., m15, block_len)`: મેસેજ રજિસ્ટરમાં ભરેલ એકલ બ્લોક પર શૂન્ય-એલોકેશન કમ્પ્રેશન કરી લિટલ-એન્ડિયન ક્રમના પ્રથમ 64-બિટ પૂર્ણાંક પાછો આપે છે

### બ્લોક-ઉપવૃક્ષો અને સમાંતર મર્જિંગ

- `hash_with(data, on_block, block_size?)`: 2ના ઘાતના બ્લોક-સાઈઝ પ્રમાણે ટ્રાવર્સ કરી દરેક બ્લોકનું `(offset, block_len, sub_hash)` આઉટપુટ કરી રૂટ હેશ પાછો આપે છે
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` ટુપલ પાછો આપે છે
- `part_hash(offset, is_only, data, block_size?)`: `offset` અલાઇનમેન્ટ પરના એકલ બ્લોક ડેટાના ઉપ-હેશની સ્વતંત્ર ગણતરી કરે છે (કુલ લંબાઈ એક બ્લોક કરતાં વધુ ન હોય તો `is_only = true` સેટ કરો)
- `merge_root(hashes)`: ક્રમવાળા દરેક બ્લોકના ઉપ-હેશને એક-વખતે મર્જ કરી રૂટ ડાઇજેસ્ટ પુનઃસ્થાપિત કરે છે
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, ઉપ-હેશનું સ્ટ્રીમિંગ ઇન્ક્રિમેન્ટલ મર્જિંગ

### સ્ટ્રિમિંગ ઇન્ક્રિમેન્ટલ ગણતરી અને અચળાંકો

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: વિવિધ પ્રકારના સ્ટ્રીમિંગ હેશર બનાવો
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` ડેટા ઇન્ક્રિમેન્ટલ ઉમેરો, ડાઇજેસ્ટ નીકાળો અથવા સ્ટેટ રીસેટ કરો
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: માનક લંબાઈ સ્થિરાંકો
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, `message()` મેથોડ પૂરી પાડે છે

## પ્રદર્શન મૂલ્યાંકન

${ ./bench.md }

મૂલ્યાંકન સોર્સ કોડ અને ચાર્ટ સ્ક્રિપ્ટ [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) માં જુઓ.
