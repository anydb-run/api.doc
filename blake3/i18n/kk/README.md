# blake3

BLAKE3 криптографиялық хэштеу және блокталған Меркл субағаштарын тексеру кітапханасы; интерфейсі мен мінез-құлқы Rust [b3_tree](https://github.com/u220/b3_tree) спецификациясымен үйлесімді.

Бір реттік хэштеуді, ағындық инкременттік хэш-қорытындыларды, XOF кез келген ұзындықтағы кеңейтілген шығыстарын, кілттік хабарлама аутентификациясын, контекстік кілт туындылауын, әр блоктың субхэшіне арналған қайтарымды шақыруларды және ағындық блоктарды біріктіруді (`Merger`) қолдайды; Native нысаналарында ARMv8 NEON және x86_64 AVX-512F+BW / AVX2 іске асыру кезінде C кеңейтулерін таратады, Wasm нысаналарында SIMD128 параллель сығуды іске қосады, Wasm-GC және JS нысаналарында нөлдік бөлінетін ресурспен жұмыс істейтін скалярлық регистрлік іске асыруды қолданады.

## Пайдалану мысалдары

`moon.pkg` ішіне енгізу:

```moonbit
import {
  "anydb/api/blake3",
}
```

Стандартты хэш-қорытындыларды, кілттік хэштерді және блоктар бойынша инкременттік біріктіруді есептеу:

```moonbit
// Стандартты бір реттік хэштеу және кесінді хэштеу
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Кілтпен аутентификация және контекст бойынша кілт туындату
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Блоктардың әрқайсысының субхэшін бір ретте шығару; үзілген жерден жалғастыру және блоктарды тексеру үшін қолданылады
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Ығысу орнындағы деректердің бір блогының субхэшін дербес есептеп, содан кейін ретімен біріктіру арқылы түпкі хэшті қалпына келтіру
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Ағындық инкременттік хэштеу, әр блоктың субхэшіне арналған қайтарымды шақырулар және түпкі хэшті ағындық біріктіру:

```moonbit
// Стандартты ағындық жазу және кеңейтілген шығыс (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Ағындық жазу және блоктардың шекарасына жеткенде субхэштерге қайтарымды шақыруларды іске қосу
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Ағындық біріктіргішті пайдаланып, субхэштерді ретімен енгізу арқылы түпкі хэшті қалпына келтіру
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Интерфейс сипаттамасы

### Негізгі дайджест пен кілт режимдері

- `empty_hash()`: бос кіріске сәйкес стандартты BLAKE3 хэш-қорытындысын қайтарады
- `hash(data)`: `BytesView` деректерінің стандартты хэш-қорытындысын есептейді
- `hash_xof(data, out_len)`: көрсетілген байт ұзындығындағы кеңейтілген шығыс дайджестін жасайды
- `keyed_hash(key, data)`: кілтті пайдаланып BLAKE3-MAC есептейді
- `derive_key(context, key_material)`: домендік ажырату контекстінің жолы негізінде кілт туындылайды
- `hash_uint64_block(m0, ..., m15, block_len)`: хабарлама регистрлеріне орналастырылған бір блокты нөлдік бөлінетін ресурспен сығып, кіші жүйе ретіменгі алғашқы 64 биттік бүтін санды қайтарады

### Блокталған субағаштар және параллель біріктіру

- `hash_with(data, on_block, block_size?)`: 2-нің дәрежесіне тең блок өлшемдерімен өтіп, әр блоктың `(offset, block_len, sub_hash)` мәндерін шығарады және түпкі хэшті қайтарады
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` кортежін қайтарады
- `part_hash(offset, is_only, data, block_size?)`: `offset` бойынша тураланған орнындағы деректердің бір блогының субхэшін дербес есептейді (жалпы ұзындық бір блок өлшемінен аспаса, `is_only = true` деп белгілеңіз)
- `merge_root(hashes)`: реттелген блоктар субхэштерін бір ретте біріктіріп түпкі хэш-қорытындысын қалпына келтіреді
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — субхэштерді ағындық инкременттік біріктіру

### Ағындық инкременттік есептеу және тұрақтылар

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: ағындық хэштегіштердің әртүрлі түрлерін құрастыру
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` деректерін инкременттік қосу, хэш-қорытындыны алу немесе күйді қайта баптау
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: стандартты ұзындық тұрақтылары
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` қателері; `message()` әдісін ұсынады

## Өнімділікті сынау

${ ./bench.md }

Бағалау дереккөздері мен графиктерді салу скрипттері [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) каталогында орналасқан.
