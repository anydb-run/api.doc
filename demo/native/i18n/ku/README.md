# demo/native

Daxwaza bingehîn a paşxaneya HTTP-ê ya xwezayî ya sepandina nimûneyê; rêçên API-ya RPC-yê ya bînarî, xalên dîtinê yên kodê piştrastkirinê û piştgiriya parametreyên rêveberiya pêvajoyên xwezayî pêşkêş dike (pelên statîk xizmet nakir).

Xizmet dema destpêkirinê [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) gazî dike da ku hooka tespîtê tomar bike, bi vî awayî di hawîrdora xwemalî de mantiqa tespîta guherandina têkçûnê ya PostgreSQL û Valkey ya wekî [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) bimeşîne.

Ji bo hevkariya aliyê pêşîn (mînak `Captcha.hix`), di `~/rs/any/webc` de `bun dev` bimeşînin û bi vê xizmeta paşîn a ku bi awayê bingehîn li ser porta `18762` guhdarî dike bi kar bînin.

## Hêmanên mîhengê

Bi guherbarên hawîrdorê navnîşana guhdarîkirinê û armanca girêdana paşîn kontrol bikin:

- `HOST` û `PORT`: host û porta guhdarîkirinê; bi awayê bingehîn `127.0.0.1` û `18762`

- `PG_URL` û `VK_URL`: Stranên girêdanê yên vebijarkî ji PostgreSQL / Valkey; piştgirî dide gelek navnîşanên nodeyên heval bi veqetandina wan bi koma

- `REUSE_PORT` û `PIN_CPU`: Swîça ji nû ve bikaranîna portê û hejmara navikê CPU-ya girêdayî

- `CTRL_UDS` û `READY_FILE`: Rêya soketa kontrolê û pelê ragihandina portê amade, ji bo skriptên ceribandinê da bi awayekî hevdem li benda destpêkirina xizmetê bimînin

## Avakirin û ceribandin

```sh
# Paşxaneya xwezayî berhev bikin û dest pê bikin (bi awayê bingehîn li http://127.0.0.1:18762 guhdarî dike)
moon run --target native demo/native

# Rûxandina ceribandinên ji-dawî-bo-dawî ku demo/native û demo/cf digirin nav xwe
bun test ./demo/test.js
```
