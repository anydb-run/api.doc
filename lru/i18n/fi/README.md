# lru

Täysin MoonBitilla toteutettu suorituskykyinen geneerinen LRU-välimuistikirjasto, joka tukee sekä Native- että Wasm-GC-kohteita.

Käyttää staattista indeksitaulukkoa yhdessä kaksinkertaisesti linkitetyn luettelon indeksien ja vapaiden lokeroiden kierrätysluettelon kanssa. Alustuksen jälkeen luku-, kirjoitus- ja poistotoiminnot suoritetaan keskimäärin vakioajassa ilman solmuobjektien toistuvaa allokointia. Kun kohteita poistetaan, tyhjennetään tai kapasiteettia pienennetään, avain-arvoviittaukset tyhjennetään automaattisesti, jotta GC voi vapauttaa muistin ajoissa.

## Käyttöesimerkki

Tuo moduuli tiedostoon `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Luo kiinteäkokoista välimuistia, tarkista osumien nostaminen ja varaa poistettavia lokeroita etukäteen:

```moonbit
// Luo enimmäiskapasiteetilla varustettu välimuisti ja kirjoita siihen avain-arvopareja
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Osumat siirtävät kohteen viimeksi käytettyjen päähän, kun taas peek säilyttää alkuperäisen järjestyksen
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Ennen uuden kohteen kirjoittamista voi poistaa vanhimman käyttämättömän kohteen etukäteen yhdistääkseen ulkoisen siivouskustannuksen
let pre_evict = cache.evict_if_full()
```

## Suunnittelu ja suorituskyky

- Alustaso käyttää kokonaislukuisia indeksejä pinon osoittajien sijasta kaksinkertaisesti linkitetyn luettelon ylläpitämiseen, mikä vähentää GC:n skannaustaakkaa ja parantaa välimuistin paikallisuutta
- Vapaiden lokeroiden luettelo yhdessä `Map[K, Int]`-indeksin kanssa takaa, että `get`, `put` ja `remove` toimivat vakioajassa
- Tarjoaa `evict_if_full()`- ja `pop_lru()`-toiminnot, joiden avulla ylemmät kerrokset (kuten PostgreSQLin esikäännettyjen lauseiden välimuisti) voivat synkronisesti yhdistää suljettujen lauseiden viestit samaan verkkokierrokseen poiston tapahtuessa
- Tukee ajonaikaista dynaamista kapasiteetin säätöä (`resize`) ja nollakapasiteetin poistotilaa

## Rajapinnan kuvaus

### Konstruointi ja kapasiteetin kysely

- `Lru(capacity)`: Rakentaa välimuistin enimmäiselementtimäärän mukaan; ei-positiivinen kapasiteetti poistaa välimuistin käytöstä automaattisesti
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Kysyvät tai pienentävät kapasiteettia dynaamisesti; ylärajan ylittyessä palauttavat poistettujen elementtien luettelon LRU-järjestyksessä

### Luku-, kirjoitus- ja poistotoiminnot

- `get(key)` / `peek(key)` / `contains(key)`: Etsivät elementtejä; vain `get` päivittää viimeksi käytetyn järjestyksen
- `peek_mru()` / `peek_lru()`: Tarkastelevat pään ja hännän elementtejä muuttamatta järjestystä
- `iter()`: Käy läpi avain-arvoparit viimeksi käytetystä kauimmin käyttämättömään järjestyksessä
- `put(key, val)` / `get_or_insert(key, init)`: Kirjoittavat tai alustavat laiskasti; kapasiteetin täyttyessä palauttavat poistetun vanhan avain-arvoparin
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Suorittavat täsmällisen poiston, poistavat yksittäisen elementin tai nollaavat sisäisen tallennuksen

Lähdekoodi ja testit ovat osoitteessa [lru](https://atomgit.com/anydb/api/tree/main/lru).
