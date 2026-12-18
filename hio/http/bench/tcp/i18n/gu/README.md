# http/bench/tcp

HTTP/1.1 લૂપબેક TCP સર્વર થ્રુપુટ તુલનાત્મક બેન્ચમાર્ક — સમાન સ્થાનિક લૂપબેક સમકાલીન લોડ ટેસ્ટ હેઠળ સ્વ-વિકસિત [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) અને સત્તાવાર `moonbitlang/core/async/http` સર્વરના પ્રદર્શનની તુલના.

મેમરી-સ્તર માઇક્રો-બેન્ચમાર્ક માટે [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) જુઓ.

## ચલાવવાની રીત

આ બેન્ચમાર્ક માત્ર Native ટાર્ગેટને સપોર્ટ કરે છે; તેને સીધું ચલાવી શકાય છે અથવા સારાંશ સ્ક્રિપ્ટ દ્વારા થ્રુપુટ તુલનાનો આઉટપુટ મેળવી શકાય છે:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## પરિક્ષણ ટેસ્ટ્સ

- `tcp_get_c1_300`: એક જ ટકાઉ કનેક્શન દ્વારા સતત `GET /health` રિક્વેસ્ટ્સ
- `tcp_get_c16_1600`: અનેક સમકાલીન ટકાઉ કનેક્શન દ્વારા `GET /health` રિક્વેસ્ટ્સ
- `tcp_put128_c16_1600`: અનેક સમકાલીન ટકાઉ કનેક્શન દ્વારા 128 બાઇટના પેલોડ સાથે `PUT /echo` ઇકો રિક્વેસ્ટ્સ મોકલવી
