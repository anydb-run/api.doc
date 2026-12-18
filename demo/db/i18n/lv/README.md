# demo/db

Adaptācijas bibliotēka datubāzu un kešatmiņas atklāšanai, kas aptver `native`, `wasm` un `wasm-gc` mērķus un ļauj novērst dublētu savienojuma kodu starp komandrindu lokālajiem pakalpojumiem un malu funkciju ieejas punktiem.

Tā reģistrē PostgreSQL un Valkey pāru mezglu savienojuma izveides un atklāšanas implementāciju [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), ļaujot galvenajai biznesa pakotnei palikt bez atkarībām no datubāzu klientiem.

## Izmantošana un saskarne

Pēc importēšanas saimnieka ieejas pakotnes `moon.pkg` failā tā jāreģistrē vienreiz pakalpojuma palaišanas posmā:

```moonbit
// Reģistrēt datubāzu un kešatmiņas atklāšanas āķus pakalpojuma inicializācijas laikā
@demo_db.register()

// Var arī tieši norādīt savienojuma virkni (atbalstītas ar komatiem atdalītas vairāku pāru mezglu adreses), lai izpildītu atklāšanu
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Saskarnes atgrieztās vērtības ir noteiktas šādi:

- Ja ievade ir tukša vai sastāv tikai no tukšiem elementiem, tiek atgriezta vērtība `"skipped"`

- Visi pāru mezgli tiek analizēti secīgi un izsaukts `@pg.PeerClient::connect` (izpildot `SELECT version()`) vai `@vk.PeerClient::connect` (izpildot `@vk.ping`); ja pirmais mezgls nav sasniedzams, automātiski tiek pārslēgts uz nākamo mezglu

- Ja atklāšana ir veiksmīga, tiek atgriezta vērtība `"ok: <servera atgrieztais teksts>"`; ja neizdodas — `"err: <kļūdas ziņojums>"`

Citi savienojuma parametri (piemēram, TLS, laika limiti un autentifikācija) tiek pārņemti no [pg](https://atomgit.com/anydb/api/tree/main/pg) un [vk](https://atomgit.com/anydb/api/tree/main/vk) URI parsētājiem.
