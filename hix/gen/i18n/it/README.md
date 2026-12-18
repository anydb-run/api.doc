# hix/gen

Generatore di codice RPC `hix` che genera automaticamente il codice di distribuzione dei routing in MoonBit e gli stub di chiamata JS/TS per il frontend a partire dal codice sorgente delle API del backend.

Scansiona le interfacce `pub async fn` in MoonBit e i tipi di dati `#icode._` nella directory specificata, assegna e persiste in modo stabile gli ID numerici delle funzioni (mantenendo i segnaposto per le funzioni eliminate) e produce inoltre un codec `icode`, un adattatore `RpcHandler` per il backend e le dichiarazioni dei tipi per il frontend.

Per il runtime del backend, consultare [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); per la definizione del protocollo, consultare [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Modalità di esecuzione

Lo strumento è eseguibile solo compilando per il target Native; la directory da scansionare e il percorso di output si specificano tramite parametri da riga di comando:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Descrizione dei parametri da riga di comando più comuni:

- `--api <dir>`: directory radice del gruppo di API da scansionare; valore predefinito: `api`
- `--gen <dir>`: directory di output per il codice di distribuzione MoonBit generato; valore predefinito: `gen`
- `--js <dir>`: directory per il codice client JS e `.d.ts` generato; valore predefinito: `web/ui`
- `--pkg-prefix <mod/path>`: prefisso completo del modulo per il pacchetto del gruppo di API (obbligatorio, ad esempio `anydb/api/demo/app/api`)
- `--write-pkg`: sovrascrive forzatamente `<gen>/moon.pkg` (di default il file viene creato solo se non esiste)
- `-h` / `--help`: stampa le istruzioni sull'uso da riga di comando

## Convenzioni di scansione e artefatti prodotti

### Ruoli riconosciuti dei parametri

Il generatore inietta automaticamente il contesto di runtime o decodifica i parametri remoti in base al tipo dei parametri di `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: inietta il contesto della richiesta e i gestori per la scrittura di header/Cookie nella risposta (la dichiarazione di `SetCookie` o `SetHeader` attiva automaticamente `writes_head: true`)
- `@core.StreamTx[T]`: contrassegna la funzione come endpoint di streaming (`is_stream: true`) e la avvolge con un mittente di streaming
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: inietta, se necessario, estrattori asincroni e genera per il frontend i relativi binding per l'autenticazione o i codici di verifica
- Altri parametri ordinari: vengono trattati come input remoti e viene generato il corrispondente decoder `icode`

### Descrizione dei file generati

- `<api>/<group>/*.icode.mbt`: genera i codec per i tipi contrassegnati con `#icode._` nel codice sorgente delle API
- `<gen>/func.mbt`: persiste le mappature delle costanti `FUNC_<GROUP>_<FUNC>` e i commenti storici di segnaposto `// removed: ...`
- `<gen>/<group>.mbt` e `<gen>/<group>.icode.mbt`: implementazioni di `RpcHandler`, costruttori del servizio e decoder multi-parametro per ciascun gruppo
- `<gen>/mount.mbt` e `<gen>/moon.pkg`: funzione `mount` per registrare con un unico comando tutti i routing `PUT /<group>` e elenco delle dipendenze del pacchetto
- `<js>/<Group>.hix/api.js` e `api.d.ts`: output per gruppo dei codec `icode` e delle interfacce di chiamata per il frontend
