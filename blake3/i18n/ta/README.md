# blake3

BLAKE3 கிரிப்டோகிராபிக் ஹேஷ் மற்றும் துண்டுப்பிரிவு மெர்க்கில் மரக்கிளை சரிபார்ப்பு நூலகம்; இடைமுகமும் செயல்பாடும் Rust [b3_tree](https://github.com/u220/b3_tree) விதிமுறைகளுடன் இணக்கமானவை.

ஒருமுறை ஹேஷிங், ஸ்ட்ரீம் முறையில் படிப்படியான சுருக்கம், XOF மூலம் எந்த நீளத்திலும் விரிவாக்கப்பட்ட வெளியீடு, சாவி செய்தி அங்கீகாரம், சூழல் சாவி உருவாக்கம், ஒவ்வொரு துண்டின் துணை-ஹேஷ் திருப்பிழைப்பு மற்றும் ஸ்ட்ரீம் துண்டுப்பிரிவு ஒருங்கிணைப்பு (`Merger`) ஆகியவற்றை ஆதரிக்கிறது. Native இலக்குகளில் ARMv8 NEON மற்றும் x86_64 AVX-512F+BW / AVX2 இயங்குநேர வழங்கல் C விரிவாக்கங்களைச் செயல்படுத்துகிறது; Wasm இலக்குகளில் SIMD128 சமநேர அழுத்தலைச் செயல்படுத்துகிறது; Wasm-GC மற்றும் JS இலக்குகளில் பூஜ்ய-ஒதுக்கீட்டு ஸ்கேலர் பதிவக அமலாக்கத்தை இயக்குகிறது.

## பயன்பாட்டு எடுத்துக்காட்டுகள்

`moon.pkg`-இல் இணைக்க:

```moonbit
import {
  "anydb/api/blake3",
}
```

தரநிலைச் சுருக்கம், சாவி ஹேஷ் மற்றும் துண்டுப்பிரிவு அடிப்படையில் படிப்படியான ஒருங்கிணைப்பைக் கணக்கிடுதல்:

```moonbit
// தரநிர்ணய ஒரே-முறை ஹேஷிங் மற்றும் சிலிஸ் ஹேஷிங்
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// சாவிச் சான்றிதழ் மற்றும் சூழல் சாவி உருவாக்கம்
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ஒவ்வொரு துண்டின் துணை-ஹேஷையும் ஒருமுறையில் வெளியிடுகிறது; இடைநிறுத்தத்திலிருந்து தொடர்வதற்கும் துண்டுப்பிரிவு சரிபார்ப்புக்கும் பயன்படும்
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// இடைவெளியில் உள்ள ஒரே தரவுத் துண்டின் துணை-ஹேஷைத் தனியாகக் கணக்கிட்டு, பின்னர் வரிசையாக ஒருங்கிணைத்து மூல ஹேஷை மீட்டெடுக்கிறது
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ஸ்ட்ரீம் முறையில் படிப்படியான ஹேஷிங், ஒவ்வொரு துண்டின் துணை-ஹேஷ் திருப்பிழைப்பு மற்றும் ஸ்ட்ரீம் முறையில் மூல ஹேஷை ஒருங்கிணைத்தல்:

```moonbit
// தரநிர்ணய ஸ்ட்ரீம் எழுதுதல் மற்றும் விரிவாக்க வெளியீடு (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// ஸ்ட்ரீம் முறையில் எழுதும்போது, துண்டு எல்லைகளில் துணை-ஹேஷ் திருப்பிழைப்பைத் தூண்டுகிறது
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ஸ்ட்ரீம் ஒருங்கிணைப்பாளரைப் பயன்படுத்தி துணை-ஹேஷ்களை வரிசையாகச் செலுத்தி மூல ஹேஷை மீட்டெடுக்கிறது
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## இடைமுக விளக்கங்கள்

### அடிப்படைச் சுருக்கம் மற்றும் சாவி முறைகள்

- `empty_hash()`: காலி உள்ளீட்டிற்குரிய தரநிலை BLAKE3 சுருக்கத்தைத் திருப்பி வழங்குகிறது
- `hash(data)`: `BytesView`-இன் தரநிலைச் சுருக்கத்தைக் கணக்கிடுகிறது
- `hash_xof(data, out_len)`: குறிப்பிட்ட பைட் நீளத்திலான விரிவாக்கக்கூடிய வெளியீட்டு சுருக்கத்தை உருவாக்குகிறது
- `keyed_hash(key, data)`: சாவியைப் பயன்படுத்தி BLAKE3-MAC-ஐக் கணக்கிடுகிறது
- `derive_key(context, key_material)`: டொமைன் பிரிப்பு சூழல் சரங்களின் அடிப்படையில் சாவியை உருவாக்குகிறது
- `hash_uint64_block(m0, ..., m15, block_len)`: செய்திப் பதிவகங்களில் நிரப்பப்பட்ட ஒரே துண்டைப் பூஜ்ய-ஒதுக்கீட்டு அழுத்தம் மூலம் செயல்படுத்தி, குறைந்த-எண் வரிசையிலான முதல் 64 பிட் முழு எண்களைத் திருப்பி வழங்குகிறது

### துண்டுப்பிரிவு மரக்கிளைகள் மற்றும் சமநேர ஒருங்கிணைப்பு

- `hash_with(data, on_block, block_size?)`: 2-ன் அடுக்குகளாக அமையும் துண்டு அளவுகளைப் பயன்படுத்தி, ஒவ்வொரு துண்டின் `(offset, block_len, sub_hash)`-ஐ வரிசையாக வெளியிட்டு மூல ஹேஷைத் திருப்பி வழங்குகிறது
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` என்ற கூட்டு மதிப்பைத் திருப்பி வழங்குகிறது
- `part_hash(offset, is_only, data, block_size?)`: `offset`-க்கு இணக்கமான இடத்தில் உள்ள ஒரே தரவுத் துண்டின் துணை-ஹேஷைத் தனியாகக் கணக்கிடுகிறது (மொத்த நீளம் ஒரு துண்டின் நீளத்தைத் தாண்டாதபோது `is_only = true` என அமைக்கவும்)
- `merge_root(hashes)`: வரிசைப்படுத்தப்பட்ட ஒவ்வொரு துண்டின் துணை-ஹேஷ்களையும் ஒருமுறையில் ஒருங்கிணைத்து மூலச் சுருக்கத்தை மீட்டெடுக்கிறது
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` ஆகியவற்றைக் கொண்டு, துணை-ஹேஷ்களை ஸ்ட்ரீம் முறையில் படிப்படியாக ஒருங்கிணைக்கிறது

### ஸ்ட்ரீம் மூலம் படிப்படியான கணக்கீடு மற்றும் மாறிலிகள்

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: பல்வேறு வகையான ஸ்ட்ரீம் ஹேஷர்களை உருவாக்குகிறது
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` தரவைப் படிப்படியாகச் சேர்த்தல், சுருக்கத்தைப் பெறுதல் அல்லது நிலையை மீட்டமைத்தல்
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: தரநிலை நீள மாறிகள்
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` ஆகியவற்றைக் கொண்டு, `message()` முறையை வழங்குகிறது

## செயல்திறன் மதிப்பீடு

${ ./bench.md }

மதிப்பீட்டு மூலக்குறிப்புகளும் வரைபட உருவாக்கும் ஸ்கிரிப்டுகளும் [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)-இல் உள்ளன.
