Apple M2 Max (ARM64) અને AMD Ryzen AI Max+ 395 (x86_64) પર આધારિત, ડિફોલ્ટ કેનવાસ કદમાં `@captcha` (Native C/SIMD અને Wasm-GC) તથા Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) ના જનન, રેન્ડરિંગ અને પ્રમાણીકરણ થ્રૂપુટની તુલના:

![MoonBit captcha અને Rust captcha_verify થ્રૂપુટ તુલના](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- પૂર્ણ જનન પ્રક્રિયામાં કણ રેન્ડરિંગ અને ડાયનામિક WebP એન્કોડિંગનો સમય અલગથી ગણાય છે; Native બેકએન્ડમાં સ્ટ્રક્ટ-એરે કણ-ફેઝ, NEON / AVX2 સ્કાયલાઇટ ડ્રોઇંગ અને બ્રાન્ચ-રહિત લાઇટ-સ્પોટ એલિયાસિંગ સક્રિય છે
- સૂચન નિર્દેશાંક નિર્દેશ (`targets`) અને ક્લિક ચકાસણી (`verify`) માં માત્ર BLAKE3 અને WyRand સ્ટેટ ગણતરીનો સમાવેશ થાય છે; પિક્સલ બફર એન્કોડ અથવા ડિકોડ કરવાની જરૂર નથી
- Wasm-GC અને Native સમાન કન્ફિગરેશન, સોલ્ટ અને સીડ હેઠળ દરેક નિર્દેશાંક પર સમાન હિટ સ્થાન આપે છે
