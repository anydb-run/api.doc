# crypto

Biblioteka rozszerzeń prymitywów kryptograficznych i generowania losowych bajtów zaimplementowana w czystym MoonBit, obsługująca jednocześnie cele Native i Wasm-GC, bez zależności od wbudowanych w runtime powiązań kryptograficznych.

Obsługuje SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 oraz porównania w stałym czasie, spełniając wymagania uwierzytelniania PostgreSQL SCRAM-SHA-256 / MD5 oraz potrzeb kodowania skrótów; w środowisku Native losowe bajty są pobierane z systemowego źródła entropii przez platformowe interfejsy kryptograficzne, natomiast w środowiskach hostujących Wasm-GC, takich jak Cloudflare Workers, można wstrzyknąć hostowe źródło losowości za pomocą hooków.

## Przykłady użycia

Import w pliku `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Obliczanie skrótów wiadomości, wyprowadzanie kluczy i porównanie w stałym czasie:

```moonbit
// Obliczanie skrótów SHA-256 i HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Wyprowadzanie klucza za pomocą PBKDF2 zgodnie z zasadami SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Użycie porównania w stałym czasie w celu uniknięcia ataków kanałem czasowym
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

W środowiskach bez losowego urządzenia systemu operacyjnego (np. Cloudflare Workers) należy w momencie startu zarejestrować hostowe źródło losowości:

```moonbit
// Wstrzyknięcie dostarczanego przez hosta generatora losowych bajtów o poziomie kryptograficznym
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Opis interfejsu

### Algorytmy skrótów i uwierzytelniania

- `sha256(data)` / `sha256_hex(data)`: obliczanie SHA-256 – surowe bajty lub ciąg szesnastkowy
- `sha1(data)` / `sha1_hex(data)`: obliczanie SHA-1 – surowe bajty lub ciąg szesnastkowy (np. weryfikacja skrótu skryptu i obliczenia podczas handshaku)
- `hmac_sha256(key, msg)`: obliczanie kodu uwierzytelniającego wiadomości HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: obliczanie klucza wyprowadzonego za pomocą PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: obliczanie skrótu MD5, przeznaczony do tradycyjnego uwierzytelniania MD5 w PostgreSQL
- `constant_time_eq(a, b)`: porównanie w stałym czasie dla wycinków bajtów o stałej długości

### Kodowanie i bezpieczna losowość

- `hex_encode(data)` / `hex_decode(str)`: kodowanie do małych liter szesnastkowych oraz ścisłe dekodowanie ciągu ASCII w formacie szesnastkowym o parzystej długości; w przypadku nieprawidłowego formatu rzucany jest błąd `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: standardowe kodowanie i dekodowanie Base64; w przypadku błędu formatu rzucany jest błąd `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: kodowanie i dekodowanie bezpiecznego dla URL Base64 bez dopełniania (RFC 4648); weryfikacja bitów końcowych i rzucanie błędu `CryptoError` w przypadku nieprawidłowego wejścia
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: pobieranie bezpiecznych losowych bajtów, rejestrowanie własnego hooka źródła losowości oraz sprawdzanie, czy bieżące środowisko posiada dostępny CSPRNG

Kod źródłowy i testy jednostkowe znajdują się w [crypto](https://github.com/anydb-run/api/tree/main/crypto).
