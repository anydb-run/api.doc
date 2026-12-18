# demo/db

Libreria di adattamento per il rilevamento di database e cache su target `native`, `wasm` e `wasm-gc`, progettata per eliminare il codice di connessione ridondante tra i servizi locali da riga di comando e gli entry point delle funzioni edge.

Registra l'implementazione per l'avvio della connessione e il rilevamento dei peer di PostgreSQL e Valkey in [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), mantenendo il pacchetto di business core privo di dipendenze da client di database.

## Utilizzo e interfaccia

Dopo l'importazione nel `moon.pkg` del pacchetto di entry point dell'host, è sufficiente registrarlo una volta durante la fase di avvio del servizio:

```moonbit
// Registra i hook per il rilevamento di database e cache durante l'inizializzazione del servizio
@demo_db.register()

// È possibile passare direttamente una stringa di connessione (supporta indirizzi di più peer separati da virgola) per eseguire il rilevamento
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

La convenzione per il valore restituito dall'interfaccia è la seguente:

- Se l'input è vuoto o contiene solo elementi vuoti, restituisce `"skipped"`

- Analizza in sequenza tutti i peer e chiama `@pg.PeerClient::connect` (eseguendo `SELECT version()`) oppure `@vk.PeerClient::connect` (eseguendo `@vk.ping`); se il primo peer non è raggiungibile, passa automaticamente al successivo

- In caso di successo restituisce `"ok: <testo restituito dal server>"`; in caso di fallimento, `"err: <messaggio di errore>"`

Per ulteriori parametri di connessione (come TLS, timeout e autenticazione) si fa riferimento ai parser URI di [pg](https://atomgit.com/anydb/api/tree/main/pg) e [vk](https://atomgit.com/anydb/api/tree/main/vk).
