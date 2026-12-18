# demo/db

Knjižnica za prilagodbu detekcije baza podataka i predmemorije za ciljeve `native`, `wasm` i `wasm-gc`, namijenjena uklanjanju duplikiranog koda za uspostavljanje veza između lokalnih usluga na naredbenom retku i ulaznih točaka rubnih funkcija.

Registrira uspostavljanje veza i detekciju peer čvorova za PostgreSQL i Valkey u [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), čime se osigurava da glavni poslovni paket nema nikakvu ovisnost o klijentima baza podataka.

## Upotreba i sučelje

Nakon uvođenja u `moon.pkg` paketa ulazne točke domaćina, dovoljno ga je registrirati jednom tijekom pokretanja usluge:

```moonbit
// Registrirajte kuke za detekciju baze podataka i predmemorije tijekom inicijalizacije usluge
@demo_db.register()

// Možete izravno prenijeti i niz za povezivanje (podržane su adrese više peer čvorova odvojene zarezima) radi izvođenja detekcije
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Konvencija povratnih vrijednosti sučelja glasi:

- Ako je ulaz prazan ili se sastoji isključivo od praznih stavki, vraća se `"skipped"`

- Peer čvorovi redom se analiziraju te se poziva `@pg.PeerClient::connect` (izvršava se `SELECT version()`) ili `@vk.PeerClient::connect` (izvršava se `@vk.ping`); ako prvi čvor nije dostupan, automatski se prelazi na sljedeći čvor

- Uspješna detekcija vraća `"ok: <tekst koji je vratio poslužitelj>"`, a neuspjeh vraća `"err: <poruka o pogrešci>"`

Dodatni parametri povezivanja (kao što su TLS, vremenski ograničnik i provjera autentičnosti) ponovno koriste URI parsere iz [pg](https://atomgit.com/anydb/api/tree/main/pg) i [vk](https://atomgit.com/anydb/api/tree/main/vk).
