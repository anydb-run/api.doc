# demo/db

Tietokantojen ja välimuistien tunnistussovituskirjasto, joka kattaa `native`-, `wasm`- ja `wasm-gc`-kohteet ja poistaa päällekkäisen yhteyskoodin komentorivipalveluiden ja reunafunctionien päätepisteiden väliltä.

Se rekisteröi PostgreSQL- ja Valkey-puolten yhteys- ja tunnistustoiminnot osoitteeseen [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), jolloin ydinliiketoimintapaketissa ei ole tietokantaasiakasriippuvuuksia.

## Käyttö ja rajapinnat

Kun kirjasto on tuotu isäntäpisteen paketin `moon.pkg`-tiedostoon, riittää rekisteröidä se kerran palvelun käynnistyksen yhteydessä:

```moonbit
// Rekisteröi tietokannan ja välimuistin tunnistuskoukut palvelun alustuksen yhteydessä
@demo_db.register()

// Tunnistuksen voi suorittaa välittämällä myös suoraan yhteysmerkkijono (tukee pilkulla erotettuja useiden puolien osoitteita)
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Rajapinnan palautusarvojen käytännöt ovat seuraavat:

- Jos syöte on tyhjä tai sisältää pelkkiä tyhjiä kohtia, palautetaan `"skipped"`

- Kaikki puolet käsitellään järjestyksessä, ja niille kutsutaan `@pg.PeerClient::connect` (suorittaa `SELECT version()`) tai `@vk.PeerClient::connect` (suorittaa `@vk.ping`); jos ensimmäinen puoli on tavoittamaton, siirrytään automaattisesti seuraavaan puoleen

- Onnistuneesta tunnistuksesta palautetaan `"ok: <palvelimen palauttama teksti>"` ja epäonnistuneesta `"err: <virhesanoma>"`

Muut yhteysparametrit (kuten TLS, aikakatkaisu ja todennus) periytyvät [pg](https://atomgit.com/anydb/api/tree/main/pg) ja [vk](https://atomgit.com/anydb/api/tree/main/vk) URI-tulkkeilta.
