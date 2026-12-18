# demo/native

Punctul de intrare nativ al backend-ului HTTP pentru aplicația de exemplu, care oferă rutare pentru interfețe RPC binare, endpoint-uri pentru coduri de verificare și suport pentru parametrii de operaționalizare a procesului nativ (fără găzduirea fișierelor statice).

La pornire, serviciul apelează [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) pentru a înregistra un hook de detecție, permițând astfel rularea în mediul nativ a logicii de detecție a failover-ului pentru PostgreSQL și Valkey, identică cu cea din [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Pentru depanarea colaborativă a frontend-ului (de exemplu `Captcha.hix`), rulați `bun dev` în `~/rs/any/webc` și utilizați-l împreună cu serviciul de backend local care ascultă implicit pe portul `18762`.

## Elemente de configurare

Controlați adresa de ascultare și ținta de conexiune a backend-ului prin variabile de mediu:

- `HOST` și `PORT`: gazda și portul de ascultare, valorile implicite fiind `127.0.0.1` și `18762`

- `PG_URL` și `VK_URL`: șiruri opționale de conexiune pentru PostgreSQL / Valkey, care permit specificarea mai multor adrese de noduri egale, separate prin virgulă

- `REUSE_PORT` și `PIN_CPU`: comutator pentru reutilizarea portului și numărul nucleului de CPU la care se leagă procesul

- `CTRL_UDS` și `READY_FILE`: calea către socket-ul de control și fișierul de notificare a portului gata, utilizate de scripturile de testare pentru a aștepta sincronizat pornirea serviciului

## Compilare și testare

```sh
# Compilați și porniți backend-ul nativ (ascultă implicit pe http://127.0.0.1:18762)
moon run --target native demo/native

# Rularea testelor end-to-end care acoperă demo/native și demo/cf
bun test ./demo/test.js
```
