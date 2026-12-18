# crypto

શુદ્ધ MoonBit માં અમલમાં મૂકાયેલી એન્ક્રિપ્શન પ્રાથમિક વિધિઓ અને રેન્ડમ બાઇટ્સ વિસ્તરણ લાઇબ્રેરી, જે Native અને Wasm-GC બંને લક્ષ્યોને સપોર્ટ કરે છે અને રનટાઇમમાં અંતર્નિહિત ક્રિપ્ટોગ્રાફી બાઇન્ડિંગ પર નિર્ભર રહેતી નથી.

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 અને કન્સ્ટન્ટ-ટાઇમ તુલનાને આવરી લે છે, જે PostgreSQL SCRAM-SHA-256 / MD5 પ્રમાણીકરણ તથા ડાઇજેસ્ટ એન્કોડિંગની જરૂરિયાતો પૂરી કરે છે; Native તરફે રેન્ડમ બાઇટ્સ પ્લેટફોર્મના ક્રિપ્ટોગ્રાફિક ઇન્ટરફેસ દ્વારા સિસ્ટમના એન્ટ્રોપી સ્રોતમાંથી વાંચવામાં આવે છે, જ્યારે Cloudflare Workers જેવા Wasm-GC હોસ્ટ પર્યાવરણમાં હુક દ્વારા હોસ્ટનો રેન્ડમ સ્રોત ઇન્જેક્ટ કરી શકાય છે.

## ઉપયોગનું ઉદાહરણ

`moon.pkg` માં આમ રજૂ કરો:

```moonbit
import {
  "anydb/api/crypto",
}
```

સંદેશનો ડાઇજેસ્ટ ગણો, કી વ્યુત્પન્ન કરો અને કન્સ્ટન્ટ-ટાઇમ ચકાસણી કરો:

```moonbit
// SHA-256 અને HMAC-SHA256 ડાઇજેસ્ટ ગણો
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 નિયમો અનુસાર PBKDF2 કી વ્યુત્પત્તિ કરો
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// ટાઇમિંગ સાઇડ-ચેનલથી બચવા માટે કન્સ્ટન્ટ-ટાઇમ તુલનાનો ઉપયોગ કરો
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

ઓપરેટિંગ સિસ્ટમના રેન્ડમ ડિવાઇસ વિનાના પર્યાવરણમાં (જેમ કે Cloudflare Workers), શરૂઆતે હોસ્ટનો રેન્ડમ સ્રોત નોંધાવો:

```moonbit
// હોસ્ટ દ્વારા પૂરા પાડવામાં આવેલા ક્રિપ્ટોગ્રાફિક-ગ્રેડ રેન્ડમ બાઇટ્સ જનરેટરને ઇન્જેક્ટ કરો
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## ઇન્ટરફેસ વિવરણી

### ડાઇજેસ્ટ અને પ્રમાણીકરણ એલ્ગોરિધમ

- `sha256(data)` / `sha256_hex(data)`: SHA-256 ના મૂળ બાઇટ્સ અથવા હેક્સાડેસિમલ સ્ટ્રિંગનો ડાઇજેસ્ટ ગણો
- `sha1(data)` / `sha1_hex(data)`: SHA-1 ના મૂળ બાઇટ્સ અથવા હેક્સાડેસિમલ સ્ટ્રિંગનો ડાઇજેસ્ટ ગણો (જેમ કે સ્ક્રિપ્ટ ડાઇજેસ્ટ ચકાસણી અને હેન્ડશેક ગણતરી)
- `hmac_sha256(key, msg)`: HMAC-SHA256 મેસેજ ઑથેન્ટિકેશન કોડ ગણો
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 વ્યુત્પન્ન કી ગણો
- `md5(data)` / `md5_hex(data)`: MD5 ડાઇજેસ્ટ ગણો, જે PostgreSQL ના પરંપરાગત MD5 પ્રમાણીકરણ માટે ઉપયોગી છે
- `constant_time_eq(a, b)`: સમાન લંબાઈના બાઇટ્સ સ્લાઇસની કન્સ્ટન્ટ-ટાઇમ તુલના

### એન્કોડિંગ અને સુરક્ષિત રેન્ડમનેસ

- `hex_encode(data)` / `hex_decode(str)`: લોઅરકેસ હેક્સાડેસિમલ એન્કોડિંગ અને કડક સમ-લંબાઈના ASCII હેક્સાડેસિમલ ડિકોડિંગ; અમાન્ય સ્વરૂપ હોય તો `CryptoError` ફેંકે છે
- `base64_encode(data)` / `base64_decode(str)`: માનક Base64 એન્કોડિંગ અને ડિકોડિંગ; અમાન્ય સ્વરૂપ હોય તો `CryptoError` ફેંકે છે
- `base64url_encode(data)` / `base64url_decode(str)`: પેડિંગ વિનાનું URL-સુરક્ષિત Base64 (RFC 4648) એન્કોડિંગ અને ડિકોડિંગ; અંતિમ બિટ્સની ચકાસણી કરે છે અને અમાન્ય ઇનપુટ હોય તો `CryptoError` ફેંકે છે
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: સુરક્ષિત રેન્ડમ બાઇટ્સ મેળવો, કસ્ટમ રેન્ડમ સ્રોત હુક નોંધાવો અને વર્તમાન પર્યાવરણમાં ઉપલબ્ધ CSPRNG છે કે નહીં તે તપાસો

સોર્સ કોડ અને યુનિટ ટેસ્ટ માટે [crypto](https://github.com/anydb-run/api/tree/main/crypto) જુઓ.
