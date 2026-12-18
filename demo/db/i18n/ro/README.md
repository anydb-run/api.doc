# demo/db

O bibliotecă de adaptare pentru detectarea bazelor de date și a cache-ului pe țintele `native`, `wasm` și `wasm-gc`, menită să elimine codul redundant de conectare între serviciile locale din linia de comandă și punctele de intrare ale funcțiilor edge.

Aceasta înregistrează implementarea de conectare și detectare a peer-ilor pentru PostgreSQL și Valkey în [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), permițând pachetului central de business să rămână fără nicio dependență de client de bază de date.

## Utilizare și interfață

După importarea în fișierul `moon.pkg` al pachetului de intrare al gazdei, este suficient să o înregistrați o singură dată în faza de pornire a serviciului:

```moonbit
// Înregistrați hook-urile de detectare a bazei de date și a cache-ului la inițializarea serviciului
@demo_db.register()

// Puteți transmite direct și un șir de conexiune (acceptă adrese multiple de noduri peer separate prin virgulă) pentru a executa detectarea
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Convenția pentru valorile returnate de interfață este următoarea:

- Când intrarea este goală sau conține doar elemente goale, se returnează `"skipped"`

- Nodurile peer sunt analizate succesiv, apelând `@pg.PeerClient::connect` (execută `SELECT version()`) sau `@vk.PeerClient::connect` (execută `@vk.ping`); dacă primul nod nu este accesibil, se trece automat la nodurile următoare

- În caz de reușită, se returnează `"ok: <textul returnat de server>"`; în caz de eșec, se returnează `"err: <mesajul de eroare>"`

Mai mulți parametri de conexiune (cum ar fi TLS, timeout-ul și autentificarea) sunt reutilizați din parserele URI ale [pg](https://atomgit.com/anydb/api/tree/main/pg) și [vk](https://atomgit.com/anydb/api/tree/main/vk).
