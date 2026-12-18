# http/bench

HTTP પ્રોટોકોલના મૂળભૂત ઘટકો, મિડલવેર પાઇપલાઇન અને HTTP/1.1 પાઇપલાઇન્ડ સેવા માટેનું માઇક્રો-બેન્ચમાર્ક સુટ, જે રિક્વેસ્ટ હેડર પાર્સિંગ, રૂટિંગ ડિસ્ટ્રિબ્યુશન અને મેમરી પાઇપ કનેક્શન પ્રોસેસિંગમાં લાગતો સમય માપે છે.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) અને [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)ને આવરી લે છે; વાસ્તવિક લૂપબેક TCP સરખામણી માટે [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) જુઓ.

## ચલાવવાની રીત

Native અથવા Wasm-GC હેઠળ મેમરી-લેવલ HTTP માઇક્રો-બેન્ચમાર્ક ચલાવો:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC માઇક્રો-બેન્ચમાર્ક અને લૂપબેક TCP સરખામણી પરીક્ષણ એક ક્લિકમાં ચલાવો:

```bash
bun ./http/bench/script/run.js
```

## મૂલ્યાંકન પ્રોજેક્ટ્સ

- `headers_get_set_64`: `Headers` માં કેસ-અસંવેદનશીલ શોધ, સેટ અને ડિલીટ ઓપરેશન્સ
- `cookie_get_multi_64`: `@base.cookie_get` દ્વારા મલ્ટી-કી-વેલ્યૂ `Cookie` રિક્વેસ્ટ હેડરમાંથી નિર્દિષ્ટ ફિલ્ડ નિષ્કર્ષિત કરે છે
- `router_mw_put_16`: `Cors`, `RealIp` અને `TraceLog` મિડલવેર સ્ટેકમાંથી પસાર થતા `Router`નું `PUT` રૂટિંગ ડિસ્ટ્રિબ્યુશન
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` દ્વારા મેમરી પાઇપ પર HTTP/1.1 પાઇપલાઇન્ડ `GET` અને `PUT` રિક્વેસ્ટ પ્રોસેસિંગ
