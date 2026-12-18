# demo/native

Punto di ingresso del backend HTTP nativo per l'applicazione di esempio, che fornisce il routing delle interfacce RPC binarie, gli endpoint per i codici di verifica e il supporto per i parametri di gestione del processo nativo (non ospita file statici).

Al momento dell'avvio, il servizio chiama [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) per registrare gli hook di rilevamento, consentendo così di eseguire in ambiente nativo la medesima logica di failover per PostgreSQL e Valkey presente in [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Per il debug congiunto del frontend (ad esempio `Captcha.hix`), eseguire `bun dev` in `~/rs/any/webc` e utilizzare in abbinamento al servizio backend, che di default ascolta sulla porta `18762`.

## Opzioni di configurazione

Controllare l'indirizzo di ascolto e il target di connessione del backend tramite variabili d'ambiente:

- `HOST` e `PORT`: host e porta di ascolto, di default `127.0.0.1` e `18762`

- `PG_URL` e `VK_URL`: stringhe di connessione facoltative per PostgreSQL / Valkey, supportano più indirizzi di nodi peer separati da virgola

- `REUSE_PORT` e `PIN_CPU`: interruttore per il riutilizzo della porta e numero del core CPU di vincolo

- `CTRL_UDS` e `READY_FILE`: percorso del socket di controllo e file di notifica della porta pronta, utilizzati dagli script di test per attendere in sincronia l'avvio del servizio

## Compilazione e test

```sh
# Compilare e avviare il backend nativo (di default ascolta su http://127.0.0.1:18762)
moon run --target native demo/native

# Eseguire i test end-to-end che coprono demo/native e demo/cf
bun test ./demo/test.js
```
