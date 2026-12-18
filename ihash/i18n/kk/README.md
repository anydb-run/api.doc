# ihash

AES раунд функциясы мен көп қабатты SIMD ағаштық жинақтауға негізделген жоғары жылдамдықты хэш, XOF және секіріске мүмкіндік беретін кілт ағыны кітапханасы; мінез-құлқы Rust [ihash](https://github.com/u220/ihash) хаттамасына сәйкес, әр backend нысандарының шығыс биттері бірдей.

Native нысандары ARMv8 Crypto AES және x86_64 AVX-512 VAES / AES-NI технологияларын пайдаланады (орындалу кезінде таңдалады, аппараттық нұсқаулар жоқ процессорларға скалярлық резервтік нұсқа арқылы қолданылады); Wasm нысандары SIMD128 VPERM AES-ті іске қосады, Wasm-GC және JS нысандары нөлдік куча бөлуі бар T-Table AES режимінде жұмыс істейді. Кітапхана әртүрлі өлшемді хэш-қорытындыларды, `Hasher` арқылы біртіндеп хэш есептеуді және `seek` / `fork` операцияларын қолдайтын `Stream` кілт ағыны оқығыштарын ұсынады.

## Қолдану мысалы

`moon.pkg` файлына енгізу:

```moonbit
import {
  "anydb/api/ihash",
}
```

Әртүрлі биттік өлшемдегі хэш-қорытындыларды есептеу, біртіндеп жазу және детерминирленген кілт ағынын туындату:

```moonbit
// Бір жолмен 64 биттік және 256 биттік хэш-қорытындыларды есептеу
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Әртүрлі скалярлар мен байт тізбектерінің үзінділерін біртіндеп ағын түрінде жазу
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Кез келген позицияға секіруге (seek) және тармақталуға (fork) мүмкіндік беретін кілт ағынын құру
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Интерфейс сипаттамасы

### Хэш-қорытынды есептеу

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: көшірмесіз `BytesView` қабылдайды және қажет болса `seed` белгілейді, әртүрлі өлшемдегі little-endian хэш-қорытындыларды есептейді
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` үшін көшірмесіз хэш-қорытынды интерфейстері

### Біртіндеп жазу және ағындық кілттер

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Өнімділікті бағалау

${ ./bench.md }

Бағалау кодтары мен графиктерді жасау скрипттері [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) бөлімінде қарастырылған.
