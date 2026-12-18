# hix/captcha

Meánbhogearraí fíorúcháin cliceáilte agus peirceáil phrótacail líne do sheirbhíseanna RPC `hix`.

Tar éis meánbhogearraí bealaigh HTTP a nascadh, déanann sé seoladh dúshláin `POST /captcha` a chláiríochtú go huathoibríoch, agus nuair a ghlaonn feidhmphróiseála RPC `extract_captcha`, díchódóidh sé comhordanáidí cliceáil an úsáideora ó lucht leathnaithe iarratais bhaisc, glaopfaidh sé ar an bhfíorú bunleibhéil, agus má theipeann air nó má tá sé in easnamh, seolfaidh sé dúshlán nua agus fráma stádais `Captcha` go huathoibríoch.

Féach [captcha](https://github.com/anydb-run/api/tree/main/captcha) le haghaidh inneall fíorúcháin cáithníní bunleibhéil; féach [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) le haghaidh stóráil shíolta gan staid bunaithe ar Valkey/Redis.

## Sampla úsáide

I `moon.pkg`, cuir isteach:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Nasc meánbhogearraí fíorúcháin agus tarraing an fíorú amach ag an deireadh RPC cosanta:

```moonbit
// Tosaigh sampla fíorúcháin bunleibhéil agus nasc an meánbhogearra (éistfidh sé le `POST /captcha` go réamhshocraithe)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Glaoigh ar an dtarraingí istigh i gcomhéadan RPC a bhfuil fíorú duine-macine de dhíth air
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Sonraíocht comhéadain

### Meánbhogearraí agus tarraingí

- `DEFAULT_CAPTCHA_PATH`: Bealach réamhshocraithe gineadh dúshláin `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Uasteastacht cainníocht bytea d'fhaisnéis leathnaithe freagra cliceáil
- `CaptchaLayer(cap, path?)`: Cur i bhfeidhm `@srv.Layer`, gabhann sé `POST <path>` agus seolann sé dúshlán códaithe `icode` agus socraíonn sé `Cache-Control: no-store`; ag an am céanna, cuireann sé an cúlra fíoraithe ar fáil do RPC thíos
- `Captcha()`: Cineál comhartha fíorúcháin rathaithe
- `extract_captcha(ctx)`: Díchódóidh sé freagra cliceáil ó `ctx.captcha_answer()` agus déanfaidh sé fíorú (ní dhéantar fíorú ach uair amháin in aghaidh na mbaisc); má tá sé in easnamh nó má theipeann ar an bhfíorú, gineann sé dúshlán nua agus scaoilfidh sé `Status(Captcha, ...)` le lucht códaithe

### Prótacal líne agus cabhair chódaithe

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Cineál phacáiste síl fíorúcháin 16 byte le fad seasta
- `WireKind` / `WireRound` / `WireChallenge`: Struchtúir phrótacail líne dúshláin a chomhfhreagraíonn do `Captcha.hix` ag an tosaigh, le tacaíocht do `icode_encode()` agus `icode_decode(bytes, limit?)`
- `ClickAnswer`: Struchtúr freagra a chuireann an tosaigh isteach, lena n-áirítear `seed` agus array comhordanáidí `clicks`
- `encode_challenge(ch)`: Tiontaíonn sé `@captcha.Challenge` ina `WireChallenge` agus déanann sé é a chódú mar bytea
- `decode_click_answer(bytes)`: Díchódóidh sé freagra an chliaint agus tabharfaidh sé ar ais `(seed, Array[@captcha.Click])`
