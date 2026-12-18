# crc

ସମ୍ପୂର୍ଣ୍ଣ MoonBitରେ କାର୍ଯ୍ୟକରିଥିବା ଲୁପ୍ ରିଡଣ୍ଡେନ୍ସି ଚେକ୍ ଲାଇବ୍ରେରି, Native, Wasm-GC, Wasm ଓ JS ଲକ୍ଷ୍ୟଗୁଡ଼ିକୁ ସମର୍ଥନ କରେ।

ଏଥିରେ CRC16-XMODEM, CRC16-CCITT-FALSE, ଏବଂ ସମାନ୍ତରାଳ ଟେବୁଲ୍-ଲୁକ୍ଅପ୍ ଅପ୍ଟିମାଇଜେସନ୍ ବିଶିଷ୍ଟ CRC32 ଓ CRC32C ଅନ୍ତର୍ଭୁକ୍ତ; ଏହା ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ଷ୍ଟ୍ରିମିଂ କାଲ୍କୁଲେଟର୍ ଓ GF(2) ମ୍ୟାଟ୍ରିକ୍ସ ମର୍ଜ୍ ଇଣ୍ଟରଫେସ୍ ମଧ୍ୟ ପ୍ରଦାନ କରେ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg`ରେ ଆମଦାନି କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/crc",
}
```

ଏକକଥରେ ଗଣନା କରନ୍ତୁ କିମ୍ବା ଖଣ୍ଡ-ଭିତ୍ତିକ ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ଗଣନା କରି ଚେକସମ୍ ମର୍ଜ୍ କରନ୍ତୁ:

```moonbit
// CRC16-XMODEM, CRC32 ଓ CRC32Cକୁ ଏକକଥରେ ଗଣନା
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// ଖଣ୍ଡ-ଭିତ୍ତିକ ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ଗଣନା ପରେ ରିସେଟ୍ କରି ପୁନଃବ୍ୟବହାର
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// ମୂଳ ଡାଟା ବିନା ଦୁଇ ଖଣ୍ଡ ଡାଟାର ଚେକସମ୍ ମର୍ଜ୍ କରାଯାଇପାରିବ
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## ଆଲଗୋରିଦମ୍ ଓ ବୈଶିଷ୍ଟ୍ୟ

- ସମସ୍ତ ଇଣ୍ଟରଫେସ୍ `BytesView` ଗ୍ରହଣ କରେ, ଖଣ୍ଡିତ ପଠନ ପାଇଁ କପି ଆବଶ୍ୟକ ନୁହେଁ
- CRC32 ଓ CRC32C ସ୍ଲାଇସ୍-ଟେବୁଲ୍ ମୁଖ୍ୟ ଲୁପ୍ ବ୍ୟବହାର କରେ; ପ୍ରତ୍ୟେକ ଇଟରେସନ୍‌ରେ ଏକାସାଙ୍ଗରେ ବହୁ ବାଇଟ୍ ପ୍ରସ୍ତୁତ କରି ବଡ଼ ଡାଟା ଖଣ୍ଡର ଥ୍ରୁପୁଟ୍ ବୃଦ୍ଧି କରେ
- `crc32_combine` ଓ `crc32c_combine` GF(2) ମ୍ୟାଟ୍ରିକ୍ସର ଦ୍ରୁତ ଘାତ ଉପରେ ଆଧାରିତ, ଲଗାରିଦମିକ୍ ସମୟରେ ଖଣ୍ଡିତ ଚେକସମ୍ ମର୍ଜ୍ କରେ

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

### ଷୋଡ଼ଶ-ବିଟ୍ ଚେକସମ୍

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: ବାଇଟ୍ ସ୍ଲାଇସ୍ କିମ୍ବା ଶୁଦ୍ଧ ASCII ଷ୍ଟ୍ରିଙ୍ଗ୍‌ର CRC16-XMODEMକୁ ଏକକଥରେ ଗଣନା କରେ (ପ୍ରାରମ୍ଭିକ ମୂଲ୍ୟ ସମ୍ପୂର୍ଣ୍ଣ ଶୂନ୍ୟ, କ୍ଲଷ୍ଟର ସ୍ଲଟ୍ ହ୍ୟାଶ୍ ପାଇଁ ଉପଯୁକ୍ତ)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSEକୁ ଏକକଥରେ ଗଣନା କରେ
- `Crc16::xmodem()` / `Crc16::ccitt()`: ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ କାଲ୍କୁଲେଟର୍ ତିଆରି କରେ; `update(chunk)`, `finalize()`, `reset()` ସହିତ ବ୍ୟବହାର କରନ୍ତୁ

### ତିରିଶ-ବିଟ୍ ଚେକସମ୍

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 ଓ Castagnoli ଚେକସମ୍‌କୁ ଏକକଥରେ ଗଣନା କରେ
- `Crc32::ieee()` / `Crc32::castagnoli()`: ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ କାଲ୍କୁଲେଟର୍ ତିଆରି କରେ; `update(chunk)`, `finalize()`, `reset()` ସହିତ ବ୍ୟବହାର କରନ୍ତୁ
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: ପାର୍ଶ୍ୱବର୍ତ୍ତୀ ଦୁଇ ଖଣ୍ଡର ଚେକସମ୍‌କୁ ସଂଯୋଜିତ ଡାଟାର ଚେକସମ୍‌ରେ ମର୍ଜ୍ କରେ

ସୋର୍ସ କୋଡ୍ ଓ ଟେଷ୍ଟ ପାଇଁ [crc](https://github.com/anydb-run/api/tree/main/crc) ଦେଖନ୍ତୁ।
