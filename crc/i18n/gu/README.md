# crc

સંપૂર્ણપણે MoonBitમાં અમલમાં મૂકાયેલી સર્ક્યુમ્ફરન્સ ચેક (CRC) લાઇબ્રેરી, જે Native, Wasm-GC, Wasm અને JS લક્ષ્યોને પણ સપોર્ટ કરે છે.

આમાં CRC16-XMODEM, CRC16-CCITT-FALSE તથા સમાંતર ટેબલ-લુકઅપથી ઑપ્ટિમાઇઝ કરાયેલ CRC32 અને CRC32C સામેલ છે; ઉપરાંત ઇન્ક્રિમેન્ટલ સ્ટ્રીમિંગ કેલ્ક્યુલેટર અને GF(2) મેટ્રિક્સ મર્જ ઇન્ટરફેસ પણ ઉપલબ્ધ છે.

## ઉપયોગનું ઉદાહરણ

`moon.pkg`માં આયાત કરો:

```moonbit
import {
  "anydb/api/crc",
}
```

એક જ વખતે ગણતરી કરો અથવા ખંડોમાં ઇન્ક્રિમેન્ટલ ગણતરી કરીને ચેકસમ્સને મર્જ કરો:

```moonbit
// CRC16-XMODEM, CRC32 અને CRC32Cની એક જ વખતે ગણતરી કરો
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// ખંડોમાં ઇન્ક્રિમેન્ટલ ગણતરી પછી રીસેટ કરીને ફરી ઉપયોગ કરો
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// મૂળ ડેટા વિના બે ડેટા સેગમેન્ટના ચેકસમ્સને મર્જ કરી શકાય છે
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## અલ્ગોરિધમ અને વિશેષતાઓ

- તમામ ઇન્ટરફેસ `BytesView` સ્વીકારે છે, તેથી સ્લાઇસ વાંચતી વખતે કોપી કરવાની જરૂર નથી
- CRC32 અને CRC32C સ્લાઇસ-ટેબલ લુકઅપવાળી મુખ્ય લૂપનો ઉપયોગ કરે છે; દરેક ઇટરેશનમાં એકસાથે અનેક બાઇટ્સ પ્રોસેસ કરીને મોટા ડેટાની થ્રુપુટ વધારે છે
- `crc32_combine` અને `crc32c_combine` GF(2) મેટ્રિક્સની ઝડપી ઘાત-ગણતરી પર આધારિત છે અને લૉગરિધમિક સમયમાં વિભાજિત ચેકસમ્સને મર્જ કરે છે

## ઇન્ટરફેસ વિગતો

### સોળ-બિટ ચેકસમ

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: બાઇટ સ્લાઇસ અથવા શુદ્ધ ASCII સ્ટ્રિંગના CRC16-XMODEMની એક જ વખતે ગણતરી કરે છે (પ્રારંભિક મૂલ્ય સંપૂર્ણ શૂન્ય હોય છે અને આ ક્લસ્ટર સ્લોટ હેશિંગ માટે યોગ્ય છે)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSEની એક જ વખતે ગણતરી કરે છે
- `Crc16::xmodem()` / `Crc16::ccitt()`: ઇન્ક્રિમેન્ટલ કેલ્ક્યુલેટર બનાવે છે, જેને `update(chunk)`, `finalize()` અને `reset()` સાથે ઉપયોગમાં લેવું

### બત્રીસ-બિટ ચેકસમ

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 અને Castagnoli ચેકસમની એક જ વખતે ગણતરી કરે છે
- `Crc32::ieee()` / `Crc32::castagnoli()`: ઇન્ક્રિમેન્ટલ કેલ્ક્યુલેટર બનાવે છે, જેને `update(chunk)`, `finalize()` અને `reset()` સાથે ઉપયોગમાં લેવું
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: સામસામે આવેલા બે ચેકસમ્સને મર્જ કરીને જોડાયેલા ડેટાનો ચેકસમ બનાવે છે

સોર્સ કોડ અને ટેસ્ટ માટે [crc](https://github.com/anydb-run/api/tree/main/crc) જુઓ.
