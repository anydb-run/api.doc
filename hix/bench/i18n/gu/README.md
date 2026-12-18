# hix/bench

`hix` RPC ફ્રેમવર્ક માઇક્રો-બેન્ચમાર્ક અને એન્ડ-ટુ-એન્ડ શેડ્યુલિંગ પરફોર્મન્સ ટેસ્ટ સૂટ, જે વાયર પ્રોટોકોલ એન્કોડિંગ-ડિકોડિંગ, Cookie એન્કોડિંગ અને સર્વર-સાઇડ કન્કરન્ટ રિક્વેસ્ટ ડિસ્ટ્રિબ્યુશનને આવરી લે છે, તથા Rust નેટિવ `hix` રેફરન્સ ઇમ્પ્લિમેન્ટેશન સાથે તુલના કરે છે.

મુખ્ય ઘટકો માટે [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) અને [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) જુઓ.

## ચલાવવાની રીત

Native અથવા Wasm-GC હેઠળ release બેન્ચમાર્ક ચલાવો:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC અને Rust કન્ટ્રોલ ગ્રુપનાં સંપૂર્ણ બેન્ચમાર્ક ચલાવીને સારાંશ આઉટપુટ કરો:

```bash
bun ./hix/bench/script/run.js
```

## મૂલ્યાંકન માપદંડો

- `frame_encode_16` / `frame_encode_into_16`: બેચ રિસ્પોન્સ ફ્રેમ્સનું સ્વતંત્ર એન્કોડિંગ અને બફર-રિયુઝ એન્કોડિંગ
- `frame_decode_16` / `frame_decode_view_16`: બેચ રિસ્પોન્સ ફ્રેમ્સનું સંપૂર્ણ ડિકોડિંગ અને ઝીરો-કોપી વ્યૂ ટ્રાવર્સલ
- `call_li_roundtrip_8`: `CallLi` બેચ રિક્વેસ્ટ `icode` એન્કોડિંગ-ડિકોડિંગ અને પેરામીટર વેરિફિકેશન રાઉન્ડટ્રિપ
- `b64url_roundtrip_64`: ડિવાઇસ Cookie ના base64url એન્કોડિંગ-ડિકોડિંગ થ્રુપુટ
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: એકલ યુનરી કૉલ, કન્કરન્ટ બેચ કૉલ અને સર્વર-સાઇડ સ્ટ્રીમિંગ પુશનું એન્ડ-ટુ-એન્ડ શેડ્યુલિંગ
- `cookie_i_existing`: `CookieI` મિડલવેર માઉન્ટ કરીને માન્ય ડિવાઇસ Cookie સાથે પૂર્ણ RPC લિંકનો સમય-વપરાશ
