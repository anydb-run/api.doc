# hix/wire

`hix` កំណត់ទម្រង់ពិធីការខ្សែប៊ីណារី RPC និងសៀវភៅស្ទូចកូដ/បំបែកកូដហ្វ្រេមគ្មានការចម្លងទិន្នន័យ។

កំណត់ទម្រង់ខ្សែសម្រាប់ការស្នើសុំប្រមាណលើកក្រុមរបស់អតិថិជន `CallLi` (កូដ `icode`) និងហ្វ្រេមឆ្លើយតបបែបលំហូររបស់ភាគីមេ `Frame` រួមបញ្ចូលការស្ទូចកូដ/បំបែកកូដលេខអវិជ្ជមានប្រវែងប្រែប្រួល LEB128 ការផ្គូផ្គងអេនុមស្ថានភាព និងការផ្ទៀងផ្ទាត់ព្រំដែនប្រមាណលើកក្រុម។

មើលការអនុវត្តការកំណត់ពេលវេលានៅពេលដំណើរការនៅ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

បង្កើតការផ្ទៀងផ្ទាត់សម្រាប់ការស្នើសុំប្រមាណលើកក្រុម និងស្ទូចកូដ/បំបែកកូដហ្វ្រេមឆ្លើយតប៖

```moonbit
// បង្កើតការហៅប្រមាណលើកក្រុមដែលមានទិន្នន័យបន្ថែម និងផ្ទៀងផ្ទាត់ព្រំដែន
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

// ស្ទូចកូដ និងធ្វើដំណើរតាមហ្វ្រេមឆ្លើយតបបែបលំហូរ
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## ការពិពណ៌នាអន្តរកម្ម

### ការស្នើសុំប្រមាណលើកក្រុម និងការបន្ថែម

- `CallLi(id_li, func_li, arg_li, extra_li?)`៖ ការពិពណ៌នាសម្រាប់ការហៅប្រមាណលើកក្រុមដែលផ្ទុកក្នុងការស្នើសុំ HTTP មួយដង គាំទ្រការផ្ទៀងផ្ទាត់ភាពស្របច្បាប់នៃប៉ារ៉ាម៉ែត្រ `icode_encode()`、`icode_decode(bytes, limit?)` និង `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`៖ បន្ទុកបន្ថែមដែលភ្ជាប់ទៅនឹងការស្នើសុំទាំងមូលក្នុងមួយប្រមាណលើក ដែលមានវាល `kind` និង `data`
- `ExtraKind`៖ អេនុមប្រភេទការបន្ថែម បច្ចុប្បន្នផ្តល់ `CaptchaAnswer` និងវិធីសាស្ត្របម្លែង `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`៖ ថេរបៃតនប្រភេទការបន្ថែមចម្លើយកូដកាប់ចារ
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`៖ ដែនកំណត់តាមលំនាំដើមសម្រាប់ការហៅប្រមាណលើកក្រុមមួយដង ដែនកំណត់ប្រវែងប៉ារ៉ាម៉ែត្រមួយ និងដែនកំណត់ទំហំខ្លួនស្នើសុំសរុប

### ហ្វ្រេមឆ្លើយតប និងម៉ាស៊ីនស្ថានភាព

- `Frame(call_id, state, payload)`៖ រចនាសម្ព័ន្ធនៃហ្វ្រេមឆ្លើយតប RPC មួយ ដែលមានទម្រង់ជា `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`៖ ស្ទូចកូដទៅជា `Bytes` ឬបន្ថែមដោយផ្ទាល់ទៅក្នុង `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`៖ បំបែកកូដហ្វ្រេមមួយពីទីតាំងផ្លាស់ប្តូរដែលកំណត់ ឬបំបែកកូដស៊ីបទិន្នន័យបន្ទុកដោយគ្មានការចម្លង ហើយប្រគល់ទីតាំងផ្លាស់ប្តូររបស់ហ្វ្រេមបន្ទាប់ត្រឡប់មកវិញ
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`៖ បំបែកកូដហ្វ្រេមឆ្លើយតបទាំងអស់ ឬធ្វើដំណើរតាមហ្វ្រេមដោយហៅមុខងារតាមហ្វ្រេមមួយៗ (បើមុខងារហៅត្រឡប់ `false` នឹងបញ្ចប់មុនពេលកំណត់)
- `State`៖ អេនុមស្ថានភាពរបស់ហ្វ្រេម រួមមាន `Ok`、`StreamItem`、`StreamEnd`、`Err`、`Captcha`、`NeedSignin`、`NoPermission`、`RateLimit`、`Timeout`、`MissFunc`、`ArgsInvalid`、`BatchLimit`、`Internal`、`MiddlewareErr` ហើយផ្តល់ `to_byte()`、`from_byte(b)` និង `is_terminal()`
- `FrameError`៖ ប្រភេទកំហុសក្នុងការបំបែកកូដហ្វ្រេម រួមមាន `Truncated`、`Overflow`、`NonMinimalVarint`、`BadState(Byte)` និង `message()`
