# icode/lib

MoonBitin sarakkeellinen binäärisen serialisoinnin ja deserialisoinnin ydinraakakirjasto, suunnattu sekä Native- (LLVM) että Wasm-GC-kohteille.

Saman tyyppiset kentät järjestetään sarakkeiksi ja puristetaan, yhdistäen pienen kokoon suuren läpäisykyvyn. Protokolla vastaa Rust-version `icode` little-endian-kaapelinprotokollaa.

## Suorituskykyarvio

${ ./bench.md }

## Asennus- ja käyttöesimerkit

Asenna riippuvuudet ja koodin generointityökalu:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Importoi ajonaika `moon.pkg`-tiedostoon (`#icode.*` kuuluu MoonBitin ulkoisten työkalujen attribuuttien nimavaruuteen, joten kompilaaja ei anna varoituksia):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Lisää `#icode._`-merkintä strukturiin tai luetelmaan, suorita `icode-gen` generoidaksesi `*.icode.mbt`-koodaus- ja dekoodauskoodin ja kutsu suoraan:

```moonbit
// Suora koodaus ja dekoodaus
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// Ulostulopuskurin uudelleenkäyttö vähentää muistiallokointia
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Mukautettu dekoodauksen pituusraja (suojaa haitallisilta vääristellyiltä syötteiltä)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## Ydinrajapinnat

- `encode`: serialisoi `Encode`-rajapinnan toteuttavan arvon deterministiseksi little-endian-bittivirraksi
- `encode_with_out`: serialisoi uudelleenkäyttämällä `Out`-puskuria
- `decode`: dekoodaa `Decode`-rajapinnan toteuttavan arvon oletusrajoilla; epäonnistuessa heittää `IcodeError`
- `decode_with_limit`: dekoodaa mukautetulla sarakkeen pituusrajalla
- `Out::new` / `Out::clear`: luo ja nollaa uudelleenkäytettävän koodauspuskurin
- `IcodeError`: dekoodausvirhe-enum (rajanylitys, virheellinen koodaus, UTF-8-tarkistuksen epäonnistuminen, kaksoisavain jne.)
