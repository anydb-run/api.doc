# demo/native

Hyrja origjinale e backend-it HTTP për aplikacionin shembull, e cila ofron rrugëzim për ndërfaqe RPC binare, pika të kontrollit të kapçës dhe mbështetje për parametrat e administrimit të procesit origjinal (pa hostuar skedarë statikë).

Gjatë nisjes, shërbimi thërret [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) për të regjistruar kllapën e kontrollit, duke ekzekutuar kështu në mjedisin vendor të njëjtën logjikë kontrolli të kalimit rezervë për PostgreSQL dhe Valkey si në [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Për testimimin e bashkërenduar të frontend-it (p.sh. `Captcha.hix`), ekzekutoni `bun dev` në `~/rs/any/webc` dhe përdoreni së bashku me shërbimin lokal të backend-it, i cili dëgjon në portin `18762` në mënyrë parazgjedhëse.

## Elementet e konfigurimit

Kontrolloni adresën e dëgjimit dhe destinacionin e lidhjes së backend-it përmes ndryshoreve të mjedisit:

- `HOST` dhe `PORT`: host-i dheporti i dëgjimit, me vlera parazgjedhëse `127.0.0.1` dhe `18762`

- `PG_URL` dhe `VK_URL`: vargjet e lidhjes PostgreSQL / Valkey (opsionale), mbështesin shumë adresa nyjesh të barabarta të ndara me presje

- `REUSE_PORT` dhe `PIN_CPU`: çelësi i ripërdorimit të portit dhe numri i bërthamës së CPU-së

- `CTRL_UDS` dhe `READY_FILE`: rruga e soketit të kontrollit dhe skedari i njoftimit për portin gati, për t'u përdorur nga skriptet e testimit për të pritur sinkronizuar nisjen e shërbimit

## Ndërtimi dhe testimi

```sh
# Kompiloni dhe nisni backend-in origjinal (dëgjon automatikisht në http://127.0.0.1:18762)
moon run --target native demo/native

# Ekzekutimi i testimeve skaj-me-skaj që mbulojnë demo/native dhe demo/cf
bun test ./demo/test.js
```
