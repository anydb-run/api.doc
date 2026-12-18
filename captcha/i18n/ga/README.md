# captcha

Cnuasach leictreonaigh chun deimhniúcháin phointeáilte a ghiniúint agus a fhíorú, ag tacú le spriocanna Native, Wasm, Wasm-GC agus JS araon.

Taispeántar íomhá an dúshláin mar bheochan dinimiciúil WebP; braitheann sé go hinmheánach ar [webp](https://github.com/anydb-run/api/tree/main/webp) chun códú beochana caillteanach a dhéanamh, agus úsáideann sé [blake3](https://github.com/anydb-run/api/tree/main/blake3) chun eascrú eochair chinntitheach a dhéanamh in éine le sruth randamach bréige WyRand chun a chinntiú go bhfuil na limistéir buailte gan staid ag teacht go díreach le cur i bhfeidhm Rust ar gach comhordanáid.

## Samplaí úsáide

Cuir isteach é i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Gine deimhniúchán, taispeáin leideanna idirghníomhacha, coinnigh iad go seasta go neamhshioncronach agus fíoraigh cliceáilte an úsáideora:

```moonbit
// Modh feidhme glana gan I/O (oiriúnach nuair a rialaíonn an t-óstach stóráil neamhshioncronach féin)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Scríobhann an t-óstach go neamhshioncronach chuig an stóras, scriosann an seed go hatamach ag an bhfíorú, agus ansin déanann sé comparáid ar chomhordanáidí an chliceáil
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Modh Store neamhshioncronach (tacaíonn sé le co-réimeas a chur ar fionraí chun stóras cúil a bhaint amach)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Gine an dúshlán agus scríobh go neamhshioncronach chuig an store (le tréimhse éaga ar scála soicindí ttl_s~)
let ch = cap.create_with_seed(seed)
// Is grafaí leideanna SVG ordaithe iad ch.rounds[0].tips, agus is sruth baithe WebP dinimiciúil é ch.rounds[0].webp

// Spreagtar del(seed) atamach chun é a ídí ag an bhfíorú; dícheanglaítear an seed tar éis an fhíoraithe
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Úsáid feidhmeanna neamhspleácha chun limistéar buailte a dhíorthú nó dúshlán aon bhabhta a ghiniúint:

```moonbit
// Díorthaigh pointí fíoraithe amháin, gan taispeáint a dhéanamh ar íomhá
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Taispeáin go neamhspleách grafaí idirghníomhacha agus WebP dinimiciúil don bhabhta ar leith
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Sonraíocht na gcomhéadon

### Conradh stórála neamhshionchróinigh

- `Store`: saintréith stórála staid dúshláin aonair neamhshionchróinigh trí cho-réimeas, ina n-áirítear `async fn put(Self, Bytes, ttl_s~ : Int32)` (chun seed agus tréimhse éaga ar scála soicindí a scríobh) agus `async fn del(Self, Bytes) -> Bool` (chun é a scriosadh go hatamach agus a fhilleadh an raibh an seed bailí nó nach raibh)
- `MemStore(max_entries?, now_ms?)`: cur i bhfeidhm tagartha `Store` atá mapáilte chuig cuimhne, ag tacú le uasteorainn eentraithe agus le callbáic uaireadóir saincheaptha

### Iontrálacha giniúna agus fíoraithe

- `Config` / `Config::default()`: socraigh leithead agus airde an chláir, cáilíocht an chódaithe, tréimhse éaga, líon na mbabhtaí agus fadtolántacht na buille
- `create_challenge(cfg, salt, seed)`: feidhm glana gan I/O a ghineann `Challenge` ina bhfuil na babhtaí go léir
- `verify_clicks(cfg, salt, seed, clicks)`: feidhm glana gan I/O a fhíoraíonn comhordanáidí an chliceáil agus stádas buailte na gcriosanna ciorclacha gan aon leithdháileadh breise
- `Captcha(store, salt, config?)`: nascann farraige cur chun cinn `salt`, socraíocht roghnach `Config` agus cúlbhoird stórála, agus fíoraíonn na paraiméadair
- `Captcha::create_with_seed(seed)`: gineann `Challenge` go neamhshioncronach agus scríobhann chuig `store` trína `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: spreagann glaoch `del(seed)` atamach chun é a ídí agus fíoraíonn comhordanáidí an chliceáil
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: ar bhonn algartam leaganaithe cinntitheach, filleann sé ar gach `Target` (lár an chiorcail agus ga na buille) agus déanann sé cinneadh an bhfuil an chomhordanáid buailte
- `generate_round(cfg, salt, seed, round_idx)`: taispeánann go neamhspleách íomhá aon bhabhta `Round` agus leideanna SVG

### Tairisigh agus earráidí

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: srianta ar fhad na farraige, fhad an seed, an tréimhse éaga réamhshocraithe, líon uasta seedanna stóráilte réamhshocraithe agus líon uasta babhtaí
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; soláthraíonn sé an modh `message()`

## Dearadh ailtireachta

- Eascrú criptéagrafach cinntitheach: úsáideann `hash_uint64_block` de [blake3](https://github.com/anydb-run/api/tree/main/blake3) chun seedanna a dhíorthú gan leithdháileadh i ríomhaireanna scálacha, i gcomhar le `WyRand` chun a chinntiú go bhfuil comhordanáidí buailte comhsheasmhach thar chúlbhoird éagsúla
- Cúlra solais nádúrtha agus próiseáil bhaisc partículas: úsáidtear réamhchomhaireamh comhpháirteanna céime cosain agus sinis trí theacl struchtúir chun dáileadh partículas; sa chúlbhoird Native, treabhaíonn leathnú C/SIMD tarraingt solais nádúrtha agus meascadh spotaí solais gan ghéag ar ARM64 NEON agus x86_64 AVX2; i ngléas eile, ritear bealaí scálacha nó SWAR agus caitheann siad amach na limistéir nach bhfeictear trí bhoscaí teaglama

## Meastóireacht ar fheidhmíocht

${ ./bench.md }

Tá socruithe an phrógraim bhunmhéadrachta agus anailís ar an am a thógann sé le fáil in [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
