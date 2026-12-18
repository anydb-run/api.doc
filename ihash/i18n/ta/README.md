# ihash

AES சுற்றுச் செயலியை அடிப்படையாகக் கொண்ட, பல அடுக்கு SIMD மர வடிவ மடிப்பைப் பயன்படுத்தும் உயர் வேக ஹேஷிங், XOF மற்றும் தாவல்-சாத்தியமான சாவிப்பாய்ம நூலகம்; Rust [ihash](https://github.com/u220/ihash) நெறிமுறையுடன் செயல்பாடு ஒத்திசைவுடையது; ஒவ்வொரு பின்னோட்டு இலக்கின் வெளியீட்டுப் பிட்களும் ஒரே மாதிரியானவை.

இயல்புநிலை இலக்கு ARMv8 Crypto AES மற்றும் x86_64 AVX-512 VAES / AES-NI ஆகியவற்றைப் பயன்படுத்துகிறது (செயல்பாட்டு நேரத்தில் பகிர்விப்பு; வன்பொருள் உத்திகள் இல்லாத செயலிகளுக்கு ஸ்கேலர் பின்னோக்கிப் பொருந்துதல்); Wasm இலக்கு SIMD128 VPERM AES-ஐ இயக்குகிறது; Wasm-GC மற்றும் JS இலக்குகள் சுழி-குவியல் ஒதுக்கீட்டு T-Table AES-ஐ இயக்குகின்றன; பல அகலச் சுருக்கங்கள், `Hasher` உயர்த்தல் ஹேஷிங் மற்றும் `seek` / `fork` ஆகியவற்றை ஆதரிக்கும் `Stream` சாவிப்பாய்ம வாசிப்பான் ஆகியவற்றை வழங்குகிறது.

## பயன்பாட்டு எடுத்துக்காட்டு

`moon.pkg`-இல் இணைக்கவும்:

```moonbit
import {
  "anydb/api/ihash",
}
```

பல பிட் அகலச் சுருக்கங்களைக் கணக்கிடுதல், உயர்த்தல் முறை எழுத்து, மற்றும் தீர்மான-சாவிப்பாய்மத்தை உருவாக்குதல்:

```moonbit
// 64 பிட் மற்றும் 256 பிட் சுருக்கங்களை ஒரே நேரத்தில் கணக்கிடுதல்
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// பல ஸ்கேலர்கள் மற்றும் பைட் துண்டுகளை உயர்த்தல் முறையில் ஓட்டமாக எழுதுதல்
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// சீரற்ற இடப்பெயர்ச்சி (seek) மற்றும் கிளைப்பிரிவு (fork) செய்யக்கூடிய சாவிப்பாய்மத்தை உருவாக்குதல்
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## இடைமுக விளக்கம்

### சுருக்கக் கணக்கீடு

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: நகல்-இல்லா `BytesView`-ஐ ஏற்று, தேவையெனில் `seed`-ஐக் குறிப்பிட்டு, வெவ்வேறு அகலங்களில் குறைந்த-பைட்-முதலில் சுருக்கங்களைக் கணக்கிடுகிறது
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]`-க்கான நகல்-இல்லா சுருக்க இடைமுகம்

### உயர்த்தல் எழுத்து மற்றும் ஓட்டச் சாவிப்பாய்மம்

- `Hasher`：`Hasher(seed?)`、`reset()`、`write_byte`、`write_uint16`、`write_uint32`、`write_uint64`、`write_uint128`、`update(view)`、`finalize`、`finalize_uint128`
- `Stream`：`Stream(data, seed?)`、`from_root(root)`、`root()`、`position()`、`seek(pos)`、`fork(label)`、`fill(dst, offset?, length?)`、`fill_uint64(dst, offset?, length?)`、`xor_in_place(buf, offset?, length?)`、`next_uint64()`

## செயல்திறன் மதிப்பீடு

${ ./bench.md }

மதிப்பீட்டு மூலக்குறிப்பு மற்றும் வரைபட உருவாக்க ஸ்கிரிப்டுகளை [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench)-இல் காணலாம்.
