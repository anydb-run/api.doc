# peer

Univerzálna knižnica na správu vysokodostupných pripojení pre viacero peerov, ktorá ponúka výber stratégií vyrovnávania zaťaženia, exponenciálne odstupňované chladenie s výpálením poistiek, singleflight slučovanie opätovných pripojení, striedavé kompenzačné vytváranie spojenia a idempotentne bezpečné prepínanie pri zlyhaní.

Vhodná pre scenáre s viacerými peerovými uzlami PostgreSQL, Valkey alebo ľubovoľnými bezstavovými serverovými uzlami; oddeluje správu pripojení od stratégií bezpečného čítania a zápisu: opätovné pripojenie a opakovanie sa vykonajú iba vtedy, keď volajúci výslovne označí operáciu ako idempotentnú (`retry=true`) a príčinou zlyhania bolo prerušenie na transportnej vrstve, čím sa zabráni tichému opakovaniu zápisných príkazov.

## Príklad použitia

Import do `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurácia zoznamu peerov, hladká vážená kruhová rotácia a oneskorenie striedavej kompenzácie:

```moonbit
// Analýza reťazca peera (ak nie je explicitne zadaný port, použije sa default_port)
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

// retry=true aktivujte iba pri operáciách len na čítanie alebo idempotentných operáciách; po prerušení pripojenia sa umožňuje prejsť na ďalšieho peera a opakovať pokus
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmy a výkon

- Vyrovnávanie zaťaženia: `Order` podporuje rýchlu cestu s preskočením triedenia pri rovnakých váhach a bez chladených uzlov; `RoundRobin` implementuje hladkú váženú kruhovú rotáciu a konštantnú rýchlu cestu pre jednotlivé uzly, pričom podľa priorít rovnomerne rozptyľuje vysokú záťaž; `Random` využíva kumulatívne vzorkovanie nenulových váh
- Exponenciálne odstupňované chladenie: pre peerov s opakovanými zlyhaniami sa uplatňuje chladenie s dvojnásobne rastúcim časom, hornú hranicu určuje `max_cooldown_ms`; po úspešnom opätovnom pripojení sa počítadlo chladenia
- Prekrížené hedgeované vytvorenie spojenia: keď je `hedge_ms` kladné a hlavné vytvorenie spojenia prekročí prahovú hodnotu hedgeovania, no spojenie stále nebolo nadviazané, vopred sa spustia záložné uzly na súťažné vytvorenie; prvý úspešný prevezme spojenie a pomalá vetva sa zruší
- Súbežné opätovné pripojenie (singleflight): opätovne využíva [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); keď viaceré koreutiny súčasne spustia opätovné pripojenie po prerušení, automaticky sa zlúčia do jedného vytvorenia spojenia

## Popis rozhrania

### Analýza a stratégia výberu uzlov

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: definujú a hromadne analyzujú peer uzly; podporujú formáty IPv4, doménové mená a `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedgeované vytvorenie spojenia a správca spojení

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: konfigurácia množiny peerov, cooldown a hedgeovania
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: podľa výberového poradie `PeerSet` spustí postupné alebo hedgeované súbežné vytvorenie spojenia
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; poskytuje metódu `message()`

## Lokálne testovanie v kontajneroch

Konfiguráciu kontajnerov v danom adresári možno použiť na simuláciu výpadku uzla a prepínanie v reálnom čase; pozri [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
