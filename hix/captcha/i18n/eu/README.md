# hix/captcha

`hix` RPC zerbitzariarentzako kliketako egiaztapen-kodearen bitartekaria eta protokolo linealaren enkapsulazioa.

HTTP bide-irteerako bitartekaria muntatu ondoren, `POST /captcha` bidezko galderen banaketa automatikoki kudeatzen du; gainera, RPC prozesatzeko funtzioak `extract_captcha` deitzen duenean, eskaera multzoko hedapen-zama-eremutik erabiltzailearen klik-koordenatuak deskodetzen ditu, behe-mailako egiaztapena deitzen du, eta huts egitean edo datuak falta direnean automatikoki galdera berria eta `Captcha` egoera-eremua bidaltzen ditu.

Behe-mailako partikulen egiaztapen-kodearen motorra [captcha](https://github.com/anydb-run/api/tree/main/captcha) atalean aurki daiteke; Valkey/Redis-en oinarritutako egoerarik gabeko hazbete-biltegiratzea, berriz, [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) atalean.

## Erabilera-adibidea

Sartu `moon.pkg` fitxategian:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Muntatu egiaztapen-kodearen bitartekaria eta atera egiaztapena babestutako RPC muturretan:

```moonbit
// Hasieratu behe-mailako egiaztapen-kodearen instancia eta muntatu bitartekaria (lehenetsita POST /captcha atarian entzuten du)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Deiatu ateratzailea behar denean gizaki-makina egiaztapena eskatzen duten RPC interfacetan barruan
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Interfazeen deskribapena

### Bitartekaria eta ateratzailea

- `DEFAULT_CAPTCHA_PATH`: erronka sortzeko bide-irteeraren balio lehenetsia `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: klik-erantzunaren hedapen-zama-eremuan onartutako byte kopuru gehiena
- `CaptchaLayer(cap, path?)`: `@srv.Layer` inplementatzen du; `POST <path>` eskaerak blokeatzen ditu, `icode` kodeko erronka itzultzen du eta `Cache-Control: no-store` ezartzen du, eta, aldi berean, ondorengo RPCentzako egiaztapen-atzealdea injektatzen du
- `Captcha()`: egiaztapen-kodea gainditu dela adierazten duen markatzaile-mota
- `extract_captcha(ctx)`: `ctx.captcha_answer()`-tik klik-erantzuna deskodetzen eta egiaztatzen du (baterako eskaera berean behin bakarrik egiaztatzen du); datuak falta direnean edo egiaztapena huts egiten duenean, erronka berri bat sortzen du eta `Status(Captcha, ...)` egoera jaurtitzen du, kodearekin baterako zama-eremuarekin

### Protokolo lineala eta kodetze-laguntza

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: 16 byte-ko luzera finkoko egiaztapen-kodearen hazbetearen ontzi-mota
- `WireKind` / `WireRound` / `WireChallenge`: aurrealdeko `Captcha.hix`-rekin bat datozen erronken protokolo linealeko egiturak; `icode_encode()` eta `icode_decode(bytes, limit?)` funtzioak onartzen dituzte
- `ClickAnswer`: aurrealdeak bidalitako erantzun-egitura; `seed` eta `clicks` koordenatu-arraya ditu barne
- `encode_challenge(ch)`: `@captcha.Challenge` mota `WireChallenge` motara bihurtzen eta byteetan kodetzen du
- `decode_click_answer(bytes)`: bezeroaren erantzuna deskodetzen du eta `(seed, Array[@captcha.Click])` itzultzen du
