# crc

ਪੂਰੀ ਤਰ੍ਹਾਂ MoonBit ਵਿੱਚ ਲਿਖੀ ਗਈ ਲੂਪ ਰਿਡੰਡੈਂਸੀ ਚੈੱਕ (CRC) ਲਾਇਬ੍ਰੇਰੀ, ਜੋ Native, Wasm-GC, Wasm ਅਤੇ JS ਟਾਰਗੇਟਾਂ ਨੂੰ ਸਪੋਰਟ ਕਰਦੀ ਹੈ।

ਇਸ ਵਿੱਚ CRC16-XMODEM, CRC16-CCITT-FALSE, ਅਤੇ ਪੈਰਲਲ ਲੁੱਕਅੱਪ-ਟੇਬਲ ਆਪਟੀਮਾਈਜ਼ੇਸ਼ਨ ਵਾਲੇ CRC32 ਅਤੇ CRC32C ਬਿਲਟ-ਇਨ ਹਨ; ਇਹ ਇੰਕ੍ਰੀਮੈਂਟਲ ਸਟ੍ਰੀਮਿੰਗ ਕੈਲਕੁਲੇਟਰ ਅਤੇ GF(2) ਮੈਟ੍ਰਿਕਸ ਮਰਜ਼ ਇੰਟਰਫੇਸ ਵੀ ਪ੍ਰਦਾਨ ਕਰਦੀ ਹੈ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਇੰਪੋਰਟ ਕਰੋ:

```moonbit
import {
  "anydb/api/crc",
}
```

ਇੱਕੋ ਵਾਰ ਗਣਨਾ ਜਾਂ ਟੁਕੜਿਆਂ ਵਿੱਚ ਇੰਕ੍ਰੀਮੈਂਟਲ ਗਣਨਾ ਕਰਕੇ ਚੈੱਕਸਮ ਮਰਜ਼ ਕਰੋ:

```moonbit
// CRC16-XMODEM, CRC32 ਅਤੇ CRC32C ਨੂੰ ਇੱਕੋ ਵਾਰ ਗਣਨਾ ਕਰੋ
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// ਟੁਕੜਿਆਂ ਵਿੱਚ ਇੰਕ੍ਰੀਮੈਂਟਲ ਗਣਨਾ ਤੋਂ ਬਾਅਦ ਰੀਸੈੱਟ ਕਰਕੇ ਮੁੜ ਵਰਤੋਂ
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// ਮੂਲ ਡਾਟਾ ਤੋਂ ਬਿਨਾਂ ਦੋ ਡਾਟਾ ਟੁਕੜਿਆਂ ਦੇ ਚੈੱਕਸਮਾਂ ਨੂੰ ਮਰਜ਼ ਕਰੋ
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## ਐਲਗੋਰਿਦਮ ਅਤੇ ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਸਾਰੇ ਇੰਟਰਫੇਸ `BytesView` ਸਵੀਕਾਰ ਕਰਦੇ ਹਨ; ਚੰਕ ਪੜ੍ਹਨ ਲਈ ਕਾਪੀ ਦੀ ਲੋੜ ਨਹੀਂ
- CRC32 ਅਤੇ CRC32C ਸਲਾਈਸਡ ਲੁੱਕਅੱਪ-ਟੇਬਲ ਵਾਲੀ ਮੁੱਖ ਲੂਪ ਵਰਤਦੇ ਹਨ; ਹਰ ਇਟਰੇਸ਼ਨ ਵਿੱਚ ਕਈ ਬਾਈਟ ਇੱਕੋ ਸਮੇਂ ਪ੍ਰੋਸੈਸ ਕਰਕੇ ਵੱਡੇ ਡਾਟਾ ਟੁਕੜਿਆਂ ਦੀ ਥਰੋਪੁੱਟ ਵਧਾਉਂਦੇ ਹਨ
- `crc32_combine` ਅਤੇ `crc32c_combine` GF(2) ਮੈਟ੍ਰਿਕਸ ਫਾਸਟ-ਪਾਵਰ ਵਿਧੀ ਤੇ ਆਧਾਰਿਤ ਹਨ ਅਤੇ ਲੌਗਰਿਦਮਿਕ ਸਮੇਂ ਵਿੱਚ ਚੰਕੀਕ੍ਰਿਤ ਚੈੱਕਸਮਾਂ ਨੂੰ ਮਰਜ਼ ਕਰਦੇ ਹਨ

## ਇੰਟਰਫੇਸ ਵੇਰਵਾ

### ਸੋਲ੍ਹਾਂ-ਬਿਟ ਚੈੱਕਸਮ

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: ਬਾਈਟ ਸਲਾਈਸ ਜਾਂ ਸ਼ੁੱਧ ASCII ਸਟ੍ਰਿੰਗ ਦਾ CRC16-XMODEM ਇੱਕੋ ਵਾਰ ਗਣਨਾ ਕਰਦੇ ਹਨ (ਸ਼ੁਰੂਆਤੀ ਮੁੱਲ ਸਾਰੇ ਜ਼ੀਰੋ, ਕਲੱਸਟਰ ਸਲਾਟ ਹੈਸ਼ਿੰਗ ਲਈ ਢੁਕਵਾਂ)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE ਨੂੰ ਇੱਕੋ ਵਾਰ ਗਣਨਾ ਕਰਦਾ ਹੈ
- `Crc16::xmodem()` / `Crc16::ccitt()`: ਇੰਕ੍ਰੀਮੈਂਟਲ ਕੈਲਕੁਲੇਟਰ ਬਣਾਉਂਦੇ ਹਨ, ਜਿਨ੍ਹਾਂ ਨੂੰ `update(chunk)`, `finalize()`, `reset()` ਨਾਲ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ

### ਤੀਹਤੀਸ-ਬਿਟ ਚੈੱਕਸਮ

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 ਅਤੇ Castagnoli ਚੈੱਕਸਮਾਂ ਨੂੰ ਇੱਕੋ ਵਾਰ ਗਣਨਾ ਕਰਦੇ ਹਨ
- `Crc32::ieee()` / `Crc32::castagnoli()`: ਇੰਕ੍ਰੀਮੈਂਟਲ ਕੈਲਕੁਲੇਟਰ ਬਣਾਉਂਦੇ ਹਨ, ਜਿਨ੍ਹਾਂ ਨੂੰ `update(chunk)`, `finalize()`, `reset()` ਨਾਲ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: ਨਾਲ-ਨਾਲ ਦੇ ਦੋ ਚੈੱਕਸਮਾਂ ਨੂੰ ਮਰਜ਼ ਕਰਕੇ ਜੋੜੇ ਡਾਟੇ ਦਾ ਚੈੱਕਸਮ ਬਣਾਉਂਦੇ ਹਨ

ਸੋਰਸ ਕੋਡ ਅਤੇ ਟੈਸਟ [crc](https://github.com/anydb-run/api/tree/main/crc) ਵਿੱਚ ਦੇਖੋ।
