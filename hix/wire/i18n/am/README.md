# hix/wire

`hix` የRPC ባይነሪ የመስመር ፕሮቶኮል ትርጓሜ እና ዜሮ-ኮፒ የፍሬም ኢንኮዲንግ/ዲኮዲንግ ላይብራሪ።

የክላይንት ስብስብ ጥያቄ `CallLi` (`icode` ኢንኮዲንግ) እና የሰርቨር ስትሪም ምላሽ ፍሬም `Frame` የመስመር ቅርጽ ይገልጻል፤ ያልተገደበ ውጫዊ የሚለዋወጥ ርዝመት ቁጥር LEB128 ኢንኮዲንግ/ዲኮዲንግ፣ የሁኔታ ኢንሱመንት ማሰራረግ እና የስብስብ ወሰን ማረጋገጫን ያካትታል።

የጊዜ-ማስኬያዣ ማስኬያ ውጤትን ለማየት [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ይመልከቱ።

## የአጠቃቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

ስብስብ ጥያቄን ይገንቡ፣ ያረጋግጡ እና የምላሽ ፍሬሞችን ኢንኮድ/ዲኮድ ያድርጉ፦

```moonbit
// ተጨማሪ ዳታ ያለውን ስብስብ ጥሪ ይገንቡ እና ወሰኑን ያረጋግጡ
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// ኢንኮድ አድርጉ እና የምላሽ ፍሬሞችን በስትሪም ይዞሩ
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## የመተግበሪያ መገጃ መግለጫ

### ስብስብ ጥያቄዎች እና ተጨማሪ መረጃ

- `CallLi(id_li, func_li, arg_li, extra_li?)`፦ በአንድ HTTP ጥያቄ ውስጥ የሚላከው የስብስብ ጥሪ መግለጫ ነው፤ `icode_encode()`፣ `icode_decode(bytes, limit?)` እና `check(batch_limit?, max_arg_len?, max_body_len?)` የመለኪያዎች ቅቡልነት ማረጋገጫን ይደግፋል።
- `CallExtra(ExtraKind, Bytes)`፦ በመላው ስብስብ ጥያቄ ላይ የሚጨመር ተጨማሪ ጭነት ነው፤ ሜዳዎቹ `kind` እና `data` ናቸው።
- `ExtraKind`፦ የተጨማሪ መረጃ ዓይነት ኢንሱመንት ነው፤ በአሁኑ ጊዜ `CaptchaAnswer` እና `to_byte()` የመለወጫ ዘዴን ያቀርባል።
- `EXTRA_CAPTCHA_ANSWER`፦ የካፕቻ መልስ ተጨማሪ ዓይነት ባይት ኮንስታንት ነው።
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`፦ በቅደም ተከተል የአንድ ስብስብ ጥሪ ከፍተኛ ወሰን፣ የአንድ መለኪያ ከፍተኛ ርዝመት እና የጥያቄው አጠቃላይ ሰውነት ከፍተኛ ወሰን ናቸው።

### የምላሽ ፍሬሞች እና የሁኔታ ማሽን

- `Frame(call_id, state, payload)`፦ የአንድ RPC ምላሽ ፍሬም መዋቅር ነው፤ ቅርጹ `varint(call_id) | state(1B) | varint(len) | payload` ነው።
- `Frame::encode()` / `Frame::encode_into(buf)`፦ ወደ `Bytes` ይኢንኮዳል ወይም በቀጥታ ወደ `@buf.ByteBuf` ይጨምራል።
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`፦ ከተወሰነ ማፈንገጫ አንድ ፍሬም ይዲኮዳል ወይም ዜሮ-ኮፒ የጭነት ቁርጥራጭ ይወስዳል፤ የሚቀጥለውን ፍሬም ማፈንገጫ ይመልሳል።
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`፦ ሁሉንም የምላሽ ፍሬሞች ይዲኮዳል ወይም በፍሬም በፍሬም ኮልባክ ይዞራል (ኮልባክ `false` ከመለሰ በፊት ይቆማል)።
- `State`፦ የፍሬም ሁኔታ ኢንሱመንት ነው፤ `Ok`፣ `StreamItem`፣ `StreamEnd`፣ `Err`፣ `Captcha`፣ `NeedSignin`፣ `NoPermission`፣ `RateLimit`፣ `Timeout`፣ `MissFunc`፣ `ArgsInvalid`፣ `BatchLimit`፣ `Internal` እና `MiddlewareErr`ን ያካትታል፤ `to_byte()`፣ `from_byte(b)` እና `is_terminal()`ን ያቀርባል።
- `FrameError`፦ የፍሬም ዲኮዲንግ ስህተት ዓይነት ነው፤ `Truncated`፣ `Overflow`፣ `NonMinimalVarint`፣ `BadState(Byte)` እና `message()`ን ያካትታል።
