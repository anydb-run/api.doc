# crc

Täysin MoonBitillä toteutettu kyttämismuistitarkistuskirjasto, joka tukee samanaikaisesti kohteita Native, Wasm-GC, Wasm ja JS.

Sisäänrakennettuna CRC16-XMODEM ja CRC16-CCITT-FALSE sekä rinnakkaisella taulukko-optimoinnilla varustetut CRC32 ja CRC32C; tarjoaa lisäksi inkrementaalisen virtalaskurin ja GF(2)-matriisien yhdistelyrajapinnan.

## Käyttöesimerkki

Tuonti tiedostoon `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Yhdenkertainen laskenta tai lohkoittainen inkrementaalinen laskenta ja tarkistussummien yhdistäminen:

```moonbit
// Laske CRC16-XMODEM, CRC32 ja CRC32C yhdellä kertaa
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Palauta tila lohkoittaisen inkrementaalisen laskennan jälkeen uudelleenkäytettäväksi
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Yhdistä kahden dataosan tarkistussummat ilman alkuperäistä dataa
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmit ja ominaisuudet

- Kaikki rajapinnat hyväksyvät tyypin `BytesView`, joten osien lukeminen ei vaadi kopiointia
- CRC32 ja CRC32C käyttävät lohkoittain taulukko-etsintää sisältävää pääsylkettä, joka käsittelee jokaisella iteraatiolla useita tavuja ja parantaa siten suurten data-erien läpäisykykyä
- `crc32_combine` ja `crc32c_combine` perustuvat GF(2)-matriisien nopeaan potenssiinlaskentaan ja yhdistävät osien tarkistussummat logaritmisessa ajassa

## Rajapintojen kuvaus

### Kuusitoistabittiset tarkistukset

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: laskee CRC16-XMODEM-tarkistussumman yhdellä kertaa tavuarviosta tai pelkästä ASCII-merkkijonosta (alkuarvo on nolla kaikissa biteissa; soveltuu klusteripaikkojen hajautusarvoihin)
- `crc16_ccitt(data)`: laskee CRC16-CCITT-FALSE-tarkistussumman yhdellä kertaa
- `Crc16::xmodem()` / `Crc16::ccitt()`: luo inkrementaalisen laskurin, jota käytetään yhdessä menetelmien `update(chunk)`, `finalize()` ja `reset()` kanssa

### Kolmekymmentäkahdeksanbittiset tarkistukset

- `crc32(data)` / `crc32c(data)`: laskee IEEE 802.3- ja Castagnoli-tarkistussummat yhdellä kertaa
- `Crc32::ieee()` / `Crc32::castagnoli()`: luo inkrementaalisen laskurin, jota käytetään yhdessä menetelmien `update(chunk)`, `finalize()` ja `reset()` kanssa
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: yhdistää vierekkäisten dataosien tarkistussummat yhdeksi liitetyn datakokonaisuuden tarkistussummaksi

Lähdekoodi ja testit löytyvät osoitteesta [crc](https://github.com/anydb-run/api/tree/main/crc).
