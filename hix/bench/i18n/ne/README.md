# hix/bench

`hix` RPC फ्रेमवर्कको माइक्रो-बेन्चमार्क र एन्ड-टु-एन्ड स्किड्युलिङ प्रदर्शन परीक्षण सुट, जसमा वायर प्रोटोकल एन्कोडिङ-डिकोडिङ, कुकी एन्कोडिङ र सर्भर-साइड समवर्ती अनुरोध वितरण समावेश छ, र Rust को नेटिभ `hix` सन्दर्भ कार्यान्वयनसँग तुलना गरिएको छ।

मुख्य घटकहरू [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) र [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) मा हेर्नुहोस्।

## चलाउने तरिका

Native वा Wasm-GC मा release बेन्चमार्क चलाउनुहोस्:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC र Rust नियन्त्रण समूहका सबै बेन्चमार्क चलाएर सारांश निर्यात गर्नुहोस्:

```bash
bun ./hix/bench/script/run.js
```

## मूल्याङ्कन परीक्षणहरू

- `frame_encode_16` / `frame_encode_into_16`: समूहगत प्रतिक्रिया फ्रेमहरूको स्वतन्त्र एन्कोडिङ र बफर पुनःप्रयोग एन्कोडिङ
- `frame_decode_16` / `frame_decode_view_16`: समूहगत प्रतिक्रिया फ्रेमहरूको पूर्ण डिकोडिङ र जीरो-कपी भ्यु ट्राभर्सल
- `call_li_roundtrip_8`: `CallLi` समूहगत अनुरोधको `icode` एन्कोडिङ-डिकोडिङ र प्यारामिटर सत्यापनको राउन्ड-ट्रिप
- `b64url_roundtrip_64`: डिभाइस कुकीको base64url एन्कोडिङ-डिकोडिङ थ्रुपुट
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: एकल युनरी कल, समवर्ती ब्याच कल र सर्भर-साइड स्ट्रिमिङ पुशको एन्ड-टु-एन्ड स्किड्युलिङ
- `cookie_i_existing`: `CookieI` मिडलवेयर माउन्ट गरेर वैध डिभाइस कुकीसहितको पूर्ण RPC लिङ्कको समय
