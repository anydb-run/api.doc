# peer

Universalus daugelio lygiaverčių galinių taškų aukštos prieinamumo ryšio valdymo biblioteka, siūlanti srauto balansavimo strategijų pasirinkimą, eksponentinį atidėjimą su vėsinimu ir grandinės nutraukimu, vienkartinį persijungimo sujungimą, susikertantį priešpriešinį ryšio nustatymą ir idempotentiškai saugą gedimo perjungimą.

Tinka scenarijams, kuriuose veikia keli lygiaverčiai PostgreSQL, Valkey arba bet kokie bebūseniai serverio mazgai, atskiriant ryšio valdymą nuo skaitymo ir rašymo saugumo politikos: persijungimas ir bandymai iš naujo atliekami tik tada, kai kviečiantysis aiškiai nurodo, kad operacija yra idempotentinė (`retry=true`), o klaidos priežastis yra transporto sluoksnio ryšio nutrūkimas, taip išvengiant nejučiomis pakartotinio rašymo komandų vykdymo.

## Naudojimo pavyzdys

Įtraukti `moon.pkg` faile:

```moonbit
import {
  "anydb/api/peer",
}
```

Nustatyti daugelio lygiaverčių galinių taškų sąrašą, sklandaus svertinio ciklinio paskirstymo strategiją ir susikertančio priešpriešinio ryšio nustatymo delsimą:

```moonbit
// Išanalizuoti galinių taškų eilutes (jei uostas aiškiai nenurodytas, naudojamas default_port)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// Įjungti retry=true tik skaitomoms arba idempotentinėms operacijoms, leidžiant po ryšio nutrūkimo persijungti į kitą galinį tašką ir pakartoti bandymą
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmai ir našumas

- Srauto balansas: `Order` palaiko greitąjį kelią, praleidžiantį rūšiavimą, kai svoriai vienodi ir nėra vė
- Eksponentinis atsilikio aušinimas: nuosekliai žlungantiems lygiaverčiams mazgams taikomas dvigubai didėjantis aušinimo laikas, viršutinė riba apribota `max_cooldown_ms`; sėkmingai persijungus aušinimo skaitiklis atstatomas
- Suipynęs apsauginis ryšio kūrimas: kai `hedge_ms` yra teigiamas, pagrindinis skambinimas, viršijęs apsaugos slenkštį, vis dar neįvykdžius ryšio, iš anksto paleidžiamas atsarginis mazgas, kad konkuruotų dėl ryšio; pirmasis sėkmingai prisijungęs perima ryšį ir atšaukia lėtosios šakos veiksmą
- Lygiagretus vienkartinis persijungimas: naudojamas [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); kai kelios korutinos vienu metu sukelia ryšio nutrūkimo persijungimą, jos automatiškai sujungiamos į vieną ryšio kūrimo operaciją

## Sąsajos aprašymas

### Mazgų išgavimo ir pasirinkimo strategija

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: apibrėžia ir masiškai išgauna lygiaverčius mazgus, palaiko IPv4, domeno vardų bei `[IPv6]:port` formatus
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Apsauginis ryšio kūrimas ir ryšių valdytojas

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: lygiaverčių mazgų rinkinys bei atsilikio ir apsauginio ryšio konfigūracija
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: pagal `PeerSet` pasirinkimo seką inicijuoja sekinį arba apsauginį lygiagrečių skambinimą
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, pateikia `message()` metodą

## Vietinis konteinerių testavimas

Kataloge esančiomis konteinerių konfigūracijomis galima imituoti mazgų gedimus ir realaus laiko persijungimus, žr. [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
