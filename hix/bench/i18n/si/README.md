# hix/bench

`hix` RPC ෆ්‍රේම්වර්ක් මයික්‍රෝ බෙන්ච්මාර්ක් සහ අන්තයෙන් අන්තයට සැකසුම් කාර්යසාධන පරීක්ෂණ කට්ටලයක්; ලයින් ප්‍රොටෝකෝල කේතනය/විකේතනය, Cookie කේතනය සහ සර්වරයාගේ සමකාලීන ඉල්ලීම් ව්‍යාප්තය ආවරණය කරන අතර, Rust මුල් `hix` යොදාගැනීම සමඟ සංසන්දනය කෙරේ

ප්‍රධාන සංරචක [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) සහ [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) හි දැක්වේ

## ක්‍රියාත්මක කිරීමේ ක්‍රමය

Native හෝ Wasm-GC යටතේ release බෙන්ච්මාර්ක් ක්‍රියාත්මක කරන්න:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC සහ Rust පාදක කණ්ඩායම සඳහා සම්පූර්ණ බෙන්ච්මාර්ක් කට්ටලය ක්‍රියාත්මක කර සාරාංශය නිකුත් කරන්න:

```bash
bun ./hix/bench/script/run.js
```

## ඇගයීමේ ව්‍යාපෘති

- `frame_encode_16` / `frame_encode_into_16`：ප්‍රතිචාර ෆ්‍රේම් සමූහය ස්වායත්තව කේතනය කිරීම සහ බෆර් ප්‍රයෝජන ගැනීමෙන් කේතනය කිරීම
- `frame_decode_16` / `frame_decode_view_16`：ප්‍රතිචාර ෆ්‍රේම් සමූහය සම්පූර්ණ විකේතනය සහ ශූන්‍ය-පිටපත් ද
- `call_li_roundtrip_8`：`CallLi` සමූහ ඉල්ලීම්වල `icode` කේතනය/විකේතනය සහ පරාමිති පරීක්ෂාවේ ආපසු-යාම
- `b64url_roundtrip_64`：උපාංග Cookie හි base64url කේතනය/විකේතනයේ ප්‍රවාහ-පරිමාව
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：එක් වර එක්-අංග කැඳවීම, සමකාලීන සමූහ කැඳවීම් සහ සේවාදායක ප්‍රවාහ-ප්‍රේෂණයේ අන්ත-අන්ත කාලසූචීකරණය
- `cookie_i_existing`：`CookieI` මැදිස්ථාපිතය දාමනය කර නීත්‍යනුකූල උපාංග Cookie එකක් දැරූ සම්පූර්ණ RPC සබැඳියේ කාල-වියදම
