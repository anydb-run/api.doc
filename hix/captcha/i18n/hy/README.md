# hix/captcha

`hix` RPC սերվերի համար նախատեսված կետ-սեղմման կապտաբանական միջնորդավորող և գծային արձանագրության փաթեթավորում։

HTTP երթուղային միջնորդավորողը կապելուց հետո ինքնաբերաբար մշակում է `POST /captcha` խնդիրների փոխանցումը, իսկ երբ RPC-ի մշակման ֆունկցիան կանչում է `extract_captcha`-ը, զանգվածային հարցման ընդլայնված բեռից ապակոդավորում է օգտատիրոջ սեղմման կոորդինատները, կանչում է հիմնական ստուգումը և, ձախողման կամ բացակայության դեպքում, ինքնաբերաբար փոխանցում նոր խնդիր ու `Captcha` վիճակի կադր։

Հիմնական մասնիկային կապտաբանական շարժիչը տե՛ս [captcha](https://github.com/anydb-run/api/tree/main/captcha), իսկ Valkey/Redis-ի հիմքով առանց վիճակի սերմերի պահոցը՝ [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk)։

## Օգտագործման օրինակ

`moon.pkg`-ում ներմուծել՝

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Կապել կապտաբանական միջնորդավորողը և պաշտպանված RPC կետում քաղել ստուգումը՝

```moonbit
// Սկզբնավորել հիմնական կապտաբանական օրինակը և կապել միջնորդավորողը (ըստ լռյալ՝ լսում է POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Մարդ-մեքենային ստուգում պահանջող RPC ինտերֆեյսի ներսում կանչել քաղողը
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Ինտերֆեյսի նկարագրություն

### Միջնորդավորողը և քաղողը

- `DEFAULT_CAPTCHA_PATH`՝ խնդիրների ստեղծման լռյալ երթուղային հասցեն՝ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`՝ սեղմման պատասխանի ընդլայնված բեռի առավելագույն թույլատրելի ծավալը՝ բայթերով
- `CaptchaLayer(cap, path?)`՝ իրականացնում է `@srv.Layer`-ը, խափանում է `POST <path>`-ը՝ վերադարձնելով `icode` կոդավորված խնդիր և սահմանելով `Cache-Control: no-store`, ինչպես նաև ստորևի RPC-ին ներարկում է ստուգման հետնաբաժինը
- `Captcha()`՝ կապտաբանական ստուգումն անցնելու նշման տեսակ
- `extract_captcha(ctx)`՝ `ctx.captcha_answer()`-ից ապակոդավորում է սեղմման պատասխանը և ստուգում այն (միևնույն զանգվածային հարցման շրջանակում ստուգվում է ընդամենը մեկ անգամ)․ բացակայության կամ ստուգման ձախողման դեպքում ստեղծում է նոր խնդիր և նետում կոդավորված բեռով `Status(Captcha, ...)`

### Գծային արձանագրություն և կոդավորման օժանդակ միջոցներ

- `Seed16(bytes)` / `Seed16::try_new(bytes)`՝ հաստատուն՝ 16 բայթի կապտաբանական սերմի փաթեթավորման տեսակ
- `WireKind` / `WireRound` / `WireChallenge`՝ խնդրի գծային արձանագրության կառուցակարգեր, համապատասխանեցված ֆրոնթենդի `Captcha.hix`-ին, աջակցում են `icode_encode()`-ին և `icode_decode(bytes, limit?)`-ին
- `ClickAnswer`՝ ֆրոնթենդի ուղարկած պատասխանի կառուցակարգ, որը պարունակում է `seed`-ը և `clicks` կոորդինատների շարքը
- `encode_challenge(ch)`՝ `@captcha.Challenge`-ը փոխակերպում է `WireChallenge`-ի և կոդավորում որպես բայթեր
- `decode_click_answer(bytes)`՝ ապակոդավորում է հաճախորդի պատասխանը և վերադարձնում `(seed, Array[@captcha.Click])`
