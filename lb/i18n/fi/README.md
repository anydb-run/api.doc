# lb

Täysin MoonBitillä toteutettu kuormantasaus- ja eksponentiaalisen backoffin algoritmi, jossa ei ole ulkoisia riippuvuuksia; tukee Native-, Wasm-GC-, Wasm- ja JS-tavoitteita.

Eriksitoista tasapainotettu painotettu kierros, tasatodennäköinen ja painotettu satunnaissotkuus sekä jitterillä varustettu katkaistu eksponentiaalinen backoff; ei sido järjestelmäkelloa tai satunnaislähdettä, mikä helpottaa deterministista yksikkötestausta ja alustojenvälistä uudelleenkäyttöä.

## Käyttöesimerkki

Tuo moduuliin `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Määritä eksponentiaalinen backoff ja tasapainotettu painotettu kierrosajoittaja:

```moonbit
// Lasketaan attempt-kertaisen uudelleenliittymisen viive, rajattu ylärajalla ja jitter-strategia sovellettu
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Luodaan painotusten perusteella tasapainotettu painotettu kierrosajoittaja
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Lasketaan ehdokassolmujen osajonon vikasiirtymisjärjestys paikan päällä
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmit ja ominaisuudet

- `Swrr` käyttää vakioajan osoittimen kierros polkua, kun kaikkien solmujen painot ovat yhtä suuret; epätasaisilla painoilla se säilyttää sileän jakautumisen ja ehkäisee suuripainoisten solmujen peräkkäisiä piikkejä
- `Swrr::order_subset`, `uniform_shuffle` ja `weighted_shuffle` tukevat kaikki indeksialueiden paikanpäällä uudelleenjärjestelyä ilman ylimääräisiä slice-varauksia
- `Backoff::delay_ms` käyttää bittitoimintoja ylärajan rajaamiseen ja `Int64`-aritmetiikkaa siirtoylivuodon estämiseen; tukee `None`-, `Full`- ja `Equal`-jitteria

## Rajapintaseloste

### Katkaistu eksponentiaalinen backoff

- `Jitter`: jitter-tilojen enum (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: luo konfiguraation ja laskee backoff-keston millisekunteina

### Tasapainotettu painotettu kierros ja sotkuus

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: luo ja nollaa ajoittimen tilan
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: valitsee seuraavan solmun tai määrittää ehdokasosajonolle prioriteettijärjestyksen
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: palautukseton tasapainotettu ja painotettu sotkuus

### Virhetyypit

- `LbError`: sisältää `InvalidBackoff`- ja `InvalidWeights`-virheet sekä tarjoaa metodin `message()`

Lähdekoodi ja testit löytyvät osoitteesta [lb](https://github.com/anydb-run/api/tree/main/lb).
