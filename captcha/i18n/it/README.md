# captcha

Libreria per la generazione e la verifica di captcha a particelle luminose, con supporto per i target Native, Wasm, Wasm-GC e JS.

L'immagine di sfida viene renderizzata come animazione WebP dinamica; internamente si affida a [webp](https://github.com/anydb-run/api/tree/main/webp) per la codifica animata lossy e, tramite [blake3](https://github.com/anydb-run/api/tree/main/blake3), alla derivazione deterministica di chiavi e al flusso pseudo-casuale WyRand, garantendo che le aree di corrispondenza senza stato siano coerenti con l'implementazione Rust per ogni coordinata.

## Esempio d'uso

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generare il captcha, renderizzare i suggerimenti interattivi, salvare in modo asincrono e verificare i clic dell'utente:

```moonbit
// Modalità funzione pura senza I/O (adatta a scenari in cui l'host gestisce autonomamente l'archiviazione asincrona)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// L'host scrive in modo asincrono nell'archiviazione, elimina atomicamente il seed durante la verifica e controlla le coordinate del clic
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Modalità Store asincrona (supporta la sospensione delle coroutine per l'integrazione con un'archiviazione backend)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Genera la sfida e la scrive asincronamente nello store (con scadenza a ttl_s~ secondi)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips contiene i grafici di suggerimento SVG in ordine; ch.rounds[0].webp contiene il flusso di byte WebP dinamico

// Durante la verifica si attiva il consumo atomico tramite del(seed) e il seed viene revocato dopo la validazione
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Utilizzare funzioni indipendenti per derivare l'area di corrispondenza o generare una singola sfida:

```moonbit
// Deriva solo i punti di verifica, senza eseguire il rendering dell'immagine
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderizza in modo indipendente i grafici interattivi e il WebP dinamico per un determinato round
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Specifiche delle interfacce

### Contratto di archiviazione asincrona

- `Store`: caratteristica per l'archiviazione asincrona e monouso dello stato di una sfida tramite coroutine; include `async fn put(Self, Bytes, ttl_s~ : Int32)` (scrive il seed e la scadenza in secondi) e `async fn del(Self, Bytes) -> Bool` (elimina atomicamente e restituisce se il seed era valido)
- `MemStore(max_entries?, now_ms?)`: implementazione di riferimento di `Store` basata su mappatura in memoria, con supporto per un limite massimo di voci e una callback personalizzata per l'orologio

### Punti di ingresso per generazione e verifica

- `Config` / `Config::default()`: configura larghezza e altezza della tela, qualità di codifica, tempo di scadenza, numero di round e tolleranza di corrispondenza
- `create_challenge(cfg, salt, seed)`: funzione pura senza I/O che genera una `Challenge` contenente tutti i round
- `verify_clicks(cfg, salt, seed, clicks)`: funzione pura senza I/O che verifica le coordinate dei clic e lo stato di corrispondenza con i cerchi, senza allocazioni aggiuntive
- `Captcha(store, salt, config?)`: associa il valore di deployment salt, una configurazione opzionale `Config` e un backend di archiviazione, verificandone i parametri
- `Captcha::create_with_seed(seed)`: genera asincronamente una `Challenge` e la scrive in `store` tramite `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: attiva la chiamata di consumo atomica `del(seed)` e verifica le coordinate dei clic
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: restituisce tutti i `Target` (centri e raggi di corrispondenza) secondo un algoritmo di disposizione deterministico e verifica se una coordinata rientra in un target
- `generate_round(cfg, salt, seed, round_idx)`: renderizza in modo indipendente l'immagine di un singolo `Round` e i suggerimenti SVG

### Costanti ed errori

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: vincoli per la lunghezza del salt, la lunghezza del seed, il tempo di scadenza predefinito, il numero massimo predefinito di seed in cache e il numero massimo di round
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; fornisce il metodo `message()`

## Progettazione architetturale

- Derivazione crittografica deterministica: utilizza `hash_uint64_block` di [blake3](https://github.com/anydb-run/api/tree/main/blake3) per derivare i seed nei registri scalari senza allocazioni; abbinata a WyRand, garantisce la coerenza delle coordinate di corrispondenza tra i diversi backend
- Sfondo a luce celeste e batch processing delle particelle: la distribuzione delle particelle precalcola le componenti di fase seno e coseno tramite un array di struct; il backend Native accelera il rendering della luce celeste e l'anti-aliasing senza branch delle macchie luminose su ARM64 NEON e x86_64 AVX2 tramite estensioni C/SIMD, mentre gli altri backend eseguono percorsi scalari o SWAR ed eliminano le aree non visibili tramite bounding box

## Valutazione delle prestazioni

${ ./bench.md }

Per la configurazione del benchmark e l'analisi dei tempi, consultare [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
