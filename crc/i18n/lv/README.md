# crc

CRC (cikliskās redundances pārbaudes) bibliotēka, pilnībā īstenota MoonBit, kas atbalsta Native, Wasm-GC, Wasm un JS mērķplatformas.

Iebūvēti CRC16-XMODEM un CRC16-CCITT-FALSE, kā arī ar paralēlu tabulas meklēšanu optimizēti CRC32 un CRC32C; pieejami inkrementālie straumes aprēķinātāji un GF(2) matricas apvienošanas saskarnes.

## Lietošanas piemērs

Importējiet failā `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Vienkārša aprēķināšana vai blokdaļu inkrementālā aprēķināšana ar pārbaudes summu apvienošanu:

```moonbit
// CRC16-XMODEM, CRC32 un CRC32C aprēķināšana vienā pieejā
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Pēc blokdaļu inkrementālās aprēķināšanas atiestatīšana un atkārtota izmantošana
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Divu datu daļu pārbaudes summu apvienošana bez sākotnējo datu pieejām
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmi un funkcionalitāte

- Visas saskarnes pieņem `BytesView`; fragmentu nolasīšanai datu kopēšana nav nepieciešama
- CRC32 un CRC32C izmanto galveno ciklu ar šķēluma tabulas meklēšanu, kurā katra iterācija vienlaikus apstrādā vairākus baitus, lai palielinātu lielu datu bloku caurlaides spēju
- `crc32_combine` un `crc32c_combine` balstās uz GF(2) matricas ātro pakāpi un apvieno daļu pārbaudes summas logaritmiskā laikā

## Saskarņu apraksts

### Sešpadsmit bitu pārbaude

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: vienkārša CRC16-XMODEM aprēķināšana baitu šķēlumam vai tīram ASCII virknei (sākuma vērtība ir pilnībā nullēta; piemērota klastera slota hašēšanai)
- `crc16_ccitt(data)`: vienkārša CRC16-CCITT-FALSE aprēķināšana
- `Crc16::xmodem()` / `Crc16::ccitt()`: inkrementālā aprēķinātāja izveide, lietojams kopā ar `update(chunk)`, `finalize()`, `reset()`

### Trīsdesmit divu bitu pārbaude

- `crc32(data)` / `crc32c(data)`: vienkārša IEEE 802.3 un Castagnoli pārbaudes summas aprēķināšana
- `Crc32::ieee()` / `Crc32::castagnoli()`: inkrementālā aprēķinātāja izveide, lietojams kopā ar `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: blakus esošo divu datu daļu pārbaudes summu apvienošana par kopīgu pārbaudes summu salipinātajiem datiem

Avotkods un testi pieejami [crc](https://github.com/anydb-run/api/tree/main/crc).
