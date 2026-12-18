# conn

Alustava yhteysmoottori, jota jaetaan PostgreSQL- ja Valkey-järjestelmien välillä. Tarjoaa täysdupleksiä mikroerien yhdistelyä tukevan Leader-Follower-putken, avainpohjaisen yksittäisyhteyden luontivälimuistipulan sekä rajatun semaforin perusteella toimivan yhteyspulan.

Täysdupleksiin perustuva sokettilukeminen ja -kirjoittaminen, epäsynkroninen kirjoitusten yhdistely, `@rt.pause()`-pohjainen erittämisen pakkaus, Leader-Follower-vastausten dekoodaus ja jakelu, rinnakkaisen peruuttamisen ohittaminen sekä eksklusiivisten transaktioiden portinhallinta on koottu samaan pakettiin, jotta ylemmän tason protokollan asiakkaat voivat keskittyä ruutujen purkaisuun ja semanttiseen kerrokseen. Alustava liukuva suoratoistolukemispuskuri `ReadBuf` sijaitsee osoitteessa [buf](https://github.com/anydb-run/api/tree/main/buf).

## Käyttöesimerkki

Tuonti tiedostossa `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Yleinen täysdupleksi-putki rakennetaan siirtokerroksen ja protokollan koodaus- ja dekoodausmukauttimien varaan, ja yhteyksiä käytetään uudelleen yhteyspulassa solmuosoitteiden perusteella:

```moonbit
// Sovitetaan Codec-välityksellä pyyntöjen ja vastausten ruutuvirtojen protokollat
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Täysdupleksi suoritetaan rinnakkain; vierekkäisten pyyntöjen kirjoitukset yhdistetään automaattisesti mikroereiksi sisäisesti
let reply = pipe.execute(wire_bytes, req)

// Yhteydet välimuistoidaan osoitteiden perusteella; rinnakkainen ensimmäinen yhteys luodaan automaattisesti yksittäisenä yhteenä
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Suunnittelu ja suorituskyky

- Mikroerien kirjoitusyhdistely: kirjoituslukon alla lähetettävät ruudut välimuistoidaan ensin ja `@rt.pause()`-kutsu antaa myönnän nykyisen mikrotehtävän ajoitusvuoron. Saman kierroksen rinnakkaiset korutiinit lähettämät viestit yhdistetään yhdeksi kirjoituskerraksi. Yläraja määräytyy `WRITE_COALESCE_LIMIT`-arvon mukaan, mikä vähentää järjestelmäkäyttöjä ja reunasuorittimen kanssa tapahtuvia menopaluuviestintää.
- Leader-Follower-lukemisen yhteensovittaminen: vain yksi johtava korutiini lukee siirtovirtaa kerrallaan. Se toimittaa tiedot vuorollaan jonon ensimmäiselle pyynnölle tai ohittaa peruutetut pyynnöt. Ennen valmiiksi saattamistaan tai poistumistaan se herättää seuraavan odottajan, mikä estää lukijoiden keskinäisen kilpailun ja putken epäjärjestyksen.
- Transaktioiden eksklusiivinen portinhallinta: `with_exclusive` estää myöhempien tavanomaisten rinnakkaispyyntöjen käsittelyn, kunnes transaktio tai erätoiminta on saatu päätökseen. Näin estetään muiden korutiinien kirjoitusten sekoittuminen transaktiovirtaan.

## Käyttöliittymän seloste

### Protokollamukauttimet ja täysdupleksi-putket

- `Codec[Req, Resp]` ja `StepResult[Resp]`: `feed`-, `step`- ja `on_fatal`-toimintojen avulla lohkoittainen binaarisyöte ja pyynnön valmistumisen arviointi irrotetaan toisistaan; `StepResult` sisältää `NeedMore`, `Done(Resp)` ja `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Luo täysduplek-yhteyden putkilinjan
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Lähetetään bittiviipale tai kirjoitetaan suoraan jaettuun `@buf.ByteBuf`:iin ja odotetaan vastausta
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Eksklusiivinen transaktioportin hallinta, yksivaiheinen pumpaus työntökehyksille sekä kirjoitusjonon tyhjyyden odotus
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Putkilinjan tilan kyselyt ja vikojen konsolidointi

### Yhteyspoolit ja virheluokittelu

- `Pool(is_closed~, close_conn~, closed_error~)`: Avaimen perusteella toteutettu single-flight-mallinen yhteyspooli, joka tarjoaa `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` ja `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Semaphoreen perustuva rajallinen lainaamis- ja palautuspooli yhteyksille, joka tukee palautettaessa terveystarkastuksen sekä `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()` ja `close()`
- `classify_error(err)` ja `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Luokitellaan alustason virheet yhtenäisiin virheluokkiin

Lähdekoodi ja testit löytyvät osoitteesta [conn](https://github.com/anydb-run/api/tree/main/conn).
