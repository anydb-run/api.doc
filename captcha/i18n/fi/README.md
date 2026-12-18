# captcha

Valopartikkelipohjainen napsautusvarmenteiden generointi- ja tarkistuskirjasto, joka tukee Native-, Wasm-, Wasm-GC- ja JS-kohteita.

Haastekuva renderöidään dynaamiseksi WebP-animaatioksi. Sisäinen riippuvuus [webp](https://github.com/anydb-run/api/tree/main/webp) hoitaa hävikillisen animaatiokoodauksen, ja [blake3](https://github.com/anydb-run/api/tree/main/blake3) -pohjainen deterministinen avaimenjohtaminen yhdessä WyRand-pseudosatunnaisvirran kanssa takaa tilattomasti toistuvat osumakohteet sekä Rust-toteutuksen koordinaattikohtaisen yhdenmukaisuuden.

## Käyttöesimerkki

Tuodaan `moon.pkg`-tiedostoon:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generoidaan varmenne, renderöidään interaktiiviset ohjeet ja tallennetaan sekä tarkistetaan käyttäjän napsautukset asynkronisesti:

```moonbit
// I/O-oton vapaa puhdas funktio (soveltuu tilanteisiin, joissa isäntä ohjaa asynkronisen tallennuksen itse)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Isäntä kirjoittaa tiedot asynkronisesti tallennukseen, poistaa seedin atomisesti tarkistuksen yhteydessä ja tarkistaa sitten napsautuskoordinaatit
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asynkroninen Store-tapa (tukee korutiinien keskeytystä ja liittämistä backend-tallennukseen)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generoidaan haaste ja kirjoitetaan se asynkronisesti storeen (ttl_s~ sekuntien vanhenemisajalla)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips sisältää järjestetyt SVG-ohjeet ja ch.rounds[0].webp dynaamisen WebP-bittivirran

// Tarkistuksen yhteydessä käynnistetään atominen del(seed)-kulutus ja seed mitätöidään tarkistuksen jälkeen
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Käytetään erillisiä funktioita osumakohdeiden määrittämiseen tai yhden kierroksen haasteen generointiin:

```moonbit
// Määritetään vain tarkistuspisteet, eikä renderöidä kuvaa
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderöidään erikseen määritetyn kierroksen interaktiiviset grafiikat ja dynaaminen WebP
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Rajapintaselostus

### Asynkronisen tallennuksen sopimus

- `Store`: korutiineille suunnattu asynkroninen tallennusrajapinta yhden haasteen tilalle. Sisältää `async fn put(Self, Bytes, ttl_s~ : Int32)` (seedin ja sekuntitason vanhenemisajan kirjoittaminen) sekä `async fn del(Self, Bytes) -> Bool` (seedin atominen poistaminen ja voimassaolotilan palauttaminen)
- `MemStore(max_entries?, now_ms?)`: muistikartoitettu `Store`-referenssitoteutus, joka tukee enimmäismäärää alkioille ja mukautettua kellon takaisinkutsua

### Generointi- ja tarkistuspisteet

- `Config` / `Config::default()`: määrittää kankaan leveyden ja korkeuden, koodauslaadun, vanhenemisajan, kierrosten määrän sekä osumatoleranssin
- `create_challenge(cfg, salt, seed)`: I/O-oton vapaa puhdas funktio, joka generoi kaikki kierrokset sisältävän `Challenge`-olion
- `verify_clicks(cfg, salt, seed, clicks)`: I/O-oton vapaa puhdas funktio, joka tarkistaa napsautuskoordinaatit ja ympyräalueiden osumatilan ilman ylimääräistä muistinvarausta
- `Captcha(store, salt, config?)`: sitoo käyttöönoton suolan `salt`, valinnaisen `Config`-asetuksen ja tallennusbackendin sekä tarkistaa parametrit
- `Captcha::create_with_seed(seed)`: generoi asynkronisesti `Challenge`-olion ja kirjoittaa sen `storeen` operaatiolla `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: käynnistää seedin atomisen `del(seed)`-kulutuksen ja tarkistaa napsautuskoordinaatit
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: palauttaa deterministisen sijoittelualgoritmin perusteella kaikki `Target`-kohteet (keskipisteet ja osumasäteet) sekä tarkistaa, osuuko koordinaatti niihin
- `generate_round(cfg, salt, seed, round_idx)`: renderöi erikseen yhden kierroksen `Round`-kuvan ja SVG-ohjeet

### Vakiot ja virheet

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: suolan ja seedin pituudet, oletusvanhenemisaika, oletusarvoinen enimmäismäärä tallennettavia seedejä sekä kierrosten enimmäismäärä
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode` ja `StoreError(String)`. Tarjoaa `message()`-metodin

## Arkkitehtuurisuunnittelu

- Deterministinen kryptografinen avaimenjohtaminen: [blake3](https://github.com/anydb-run/api/tree/main/blake3) -kirjaston `hash_uint64_block`-funktiolla johdetaan seedejä nolla-allokoinnilla skalaarirekistereissä. Yhdessä `WyRandin` kanssa tämä takaa osumakoordinaattien yhdenmukaisuuden backendien välillä
- Taustavalon ja hiukkasten erätyöstö: hiukkasten jakautuminen lasketaan ennakolta strukturoituun taulukkoon käyttäen sinin ja kosinin vaihekomponentteja. Native-backendissa C/SIMD-laajennukset nopeuttavat ARM64 NEON- ja x86_64 AVX2 -taustavalon piirtämistä sekä haarautumattomia valopilkkujen päällekkäisyyksiä. Muissa backendeissa käytetään skalaarista tai SWAR-polkua, ja näkymättömät alueet karsitaan rajauslaatikon avulla

## Suorituskykyarvio

${ ./bench.md }

Vertailuohjelma ja suoritusajan analysointiasetukset löytyvät osoitteesta [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
