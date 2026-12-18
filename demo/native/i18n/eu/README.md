# demo/native

Adibide-aplikazioaren jatorrizko HTTP atzeko muturraren sarrera-puntua; RPC interfaserako bideatze binarioa, egiaztapen-kode muturrak eta jatorrizko prozesuen kudeaketa-parametroak eskaintzen ditu (fitxategi estatikorik ez ditu alokatzen).

Zerbitzak abiaraztean [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) deitu eta hautemate-ankelak erregistratzen ditu; horrela, jatorrizko ingurunean [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf)-rekin bat datorren PostgreSQL eta Valkey akats-aldaketa hautemate-logika exekutatzen du.

Aurrealdeko bateragarritasun-probetarako (adibidez, `Captcha.hix`), `~/rs/any/webc` direktorioan exekutatu `bun dev`, eta erabili atzeko zerbitzu honekin batera; honek `18762` portuan entzuten du lehenetsita.

## Konfigurazio-elementuak

Kontrolatu entzuteko helbidea eta atzeko muturrerako konexio-helburua ingurune-aldagaien bidez:

- `HOST` eta `PORT`: entzuteko ostalaria eta portua; lehenetsita `127.0.0.1` eta `18762`

- `PG_URL` eta `VK_URL`: PostgreSQL / Valkey konekzio-kate aukeratuak; komarekin bereizitako nodo parekoen helbide anitz onartzen ditu

- `REUSE_PORT` eta `PIN_CPU`: atakak berrerabiltzeko komutagailua eta CPU nukleorako lotura-zenbakia

- `CTRL_UDS` eta `READY_FILE`: kontrol-socketaren bidea eta prestutasun-atako jakinarazpen-fitxategia; proba-eskriptek zerbitzua abiarazi arte sinkronikoki itxaron dezaten

## Eraikuntza eta probak

```sh
# Konpilatu eta abiarazi atzeko mutur jatorra (lehenetsita http://127.0.0.1:18762 helbidean entzuten du)
moon run --target native demo/native

# Exekutatu demo/native eta demo/cf estaltzen dituzten muturretik muturrerako probak
bun test ./demo/test.js
```
