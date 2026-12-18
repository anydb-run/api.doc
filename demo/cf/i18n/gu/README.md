# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) પર આધારિત, Cloudflare Workers Wasm-GC માં બાઈનરી RPC અને કૅપ્ટચા ઇન્ટરફેસ ચલાવતું બેક-એન્ડ ઉલ્લેચન; `cloudflare:sockets` દ્વારા PostgreSQL અને Valkey નોડ્સની ઓળખ (સ્ટેટિક ફાઇલ્સનું હોસ્ટિંગ નહીં).

ડાયનેમિક અરજીઓ non-JSPI કૉલબેક બ્રિજિંગ દ્વારા MoonBit કોરૂટિનમાં પ્રવેશ કરે છે, જે મૂળ એન્ટ્રી પોઇન્ટ જેવું જ બિઝનેસ રાઉટિંગ અને ઘણા-નોડ ફેલોવર ટેકઓવર પૂર્ણ કરે છે.

ફ્રન્ટ-એન્ડ ઇન્ટિગ્રેશન (જેમ કે `Captcha.hix`) માટે `~/rs/any/webc` માં `bun dev` ચલાવો, અને ડિફૉલ્ટરૂપે `18762` પોર્ટ પર સાંભળતું `bun demo/cf/dev.js` સાથે વપરાશ કરો.

## આર્કિટેક્ચર અને પુનઃપ્રયોગ

- ક્રોસ-ટાર્ગેટ પ્રોબ એડેપ્ટેશન લાઇબ્રેરી [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL` અને `VK_URL` પાર્સિંગ તથા મલ્ટિ-નોડ ડિટેક્શન લૉજિકનું એન્કેપ્સ્યુલેશન, જે આ ઉદાહરણ અને [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) બંને દ્વારા કૉલ કરવામાં આવે છે
- એન્ટ્રી ગ્લૂ [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): મોડ્યુલ ઇનિશિયલાઇઝેશન વખતે `@cf_sock.init_cf_sockets()`, `@demo_db.register()` અને રૂટિંગ ફૅક્ટરી રજિસ્ટર કરે છે, તથા હોસ્ટને `cf_on` અને `http_start` એક્સપોર્ટ કરે છે
- સોકેટ બ્રિજ આંતરદ્વાર [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): શુદ્ધ HTTP બ્રિજિંગની ધોરણ પર `cloudflare:sockets` લગાવેલ, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) દ્વારા અરજીઓ સીધી બ્રિજ સ્તરમાં ફરવૉર્ડ કરવામાં આવે છે
- સામાન્ય સ્ક્રિપ્ટ અને ટેસ્ટ સહાયકો: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) બાઇનરી ફ્રેમ એન્કોડિંગ-ડિકોડિંગ અને ફંક્શન આઇડેન્ટિફાયર પાર્સિંગની જવાબદારી સંભાળે છે; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) `workerd` રન ડિરેક્ટરી તૈયાર કરે છે; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) સ્થાનિક સિમ્યુલેટેડ સેવા પૂરી પાડે છે

## પ્રદર્શન અને વોલ્યુમ ઑપ્ટિમાઇઝેશન

- ઇનલાઇન SIMD128 ઇન્સ્ટ્રક્શન: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm` અને `wasm-gc` ટાર્ગેટ પર [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) સક્રિય કરે છે, `@simd` વેક્ટર ઇન્સ્ટ્રક્શન દ્વારા બફર બાઇટ રિટ્રિવલને ઝડપી કરે છે
- એકીકૃત ઑપ્ટિમાઇઝેશન પ્રીસેટ: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) અને [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) Cloudflare Workers દ્વારા સમર્થિત ફીચર સેટનું સંચાલન કરે છે, અને [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) અને [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) દ્વારા ડિફૉલ્ટ રીતે સક્રિય થાય છે
- રિલીઝ કટડાવ અને ડીબગિંગ સંતુલન: Release બિલ્ડમાં `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` અને `--strip-*` દ્વારા ડીબગિંગ સેક્શનો દૂર કરવામાં આવે છે; Debug બિલ્ડમાં `-O1 -g` ઉપયોગ કરી ડીબગિંગ સિમ્બલ્સ જાળવવામાં આવે છે, સ્ક્રિપ્ટ `--opt` દ્વારા ઑપ્ટિમાઇઝેશન લેવલ ઓવરરાઇટ કરી શકે છે
- લિંક સમયનું સ્ટ્રિંગ ઑપ્ટિમાઇઝેશન: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) `use-js-builtin-string` અને `imported-string-constants` સક્રિય કરે છે, `wasm_esm_integration_builtins` સાથે સ્ટ્રિંગ બ્રિજનું વોલ્યુમ ઘટાડે છે

## કૉન્ફિગરેશન માર્ગદર્શિકા

- ટાર્ગેટ Worker નામ: સ્થાનિક `demo/cf/conf/cf/CF.js` માં `CF_NAME` એક્સપોર્ટ કરો, અથવા એન્વાયરનમેન્ટ વેરિયેબલ `CF_WORKER_NAME` દ્વારા ઓવરરાઇટ કરો; કૉન્ફિગર ન કરવામાં આવે તો [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) પર ફેરફેલ થાય છે
- ઇન્ટરફેસ ક્રેડેન્શિયલ્સ: `~/.config/token/cf.js` માં `CF_TOKEN` અને `CF_ID` એક્સપોર્ટ કરો
- ડેટાબેઝ અને કૅશ ડિટેક્શન: `demo/cf/conf/cf/env.js` અથવા પર્યાવરણ ચલોમાં `PG_URL`, `VK_URL` સેટ કરો; અનેક સમકક્ષ નોડ્સને અંગ્રેજી કોમાથી અલગ કરો; [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) તેને `secret_text` તરીકે ઓળખીને અપલોડ-બાઇન્ડિંગ કરશે

```sh
# અનેક નોડ્સના કનેક્શન સ્ટ્રિંગનું ઉદાહરણ
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## ચાલુ કરવું અને ડિપ્લોય કરવું

```sh
# demo/native અને demo/cf ને કવર કરતો એન્ડ-ટુ-એન્ડ ટેસ્ટ ચલાવો (SIMD128, RPC, કૅપ્ટચા અને ફેલોવર ટેકઓવરનું ચકાસણું)
bun test ./demo/test.js

# લોકલ workerd ડેવ સર્વિસ શરૂ કરો (ડિફૉલ્ટરૂપે http://127.0.0.1:18762 પર સાંભળે છે)
bun demo/cf/dev.js

# Debug અને Release ઑપ્ટિમાઇઝેશન લેવલ પર અલગ-અલગ કોડ બિલ્ડ કરો
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# પેકેજિંગ અને ઑપ્ટિમાઇઝેશન કરી Cloudflare Workers પર અપલોડ-ડિપ્લોય કરો, તથા ઑનલાઇન ચકાસણી ચલાવો
bun demo/cf/dist.js
```
