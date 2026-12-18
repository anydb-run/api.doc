# hix/bench

Tabhairt tástála mionbhunlíne agus feidhmíochta seolta ceann go ceann do fhráma RPC `hix`, lena n-áirítear códú/déchódú prótacail líne, códú Chóicí agus dáileadh iarratais chomhuaineacha ar an bhfreastalaí, agus comparáid leis an gcur i bhfeidhm tagartha dúchasach Rust `hix`.

Féach na príomh-chomhpháirteanna i [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) agus [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Conas é a rith

Reáchtáil an mionbhunlíne release faoi Native nó Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Reáchtáil an tsraith iomlán mionbhunlíne Native, Wasm-GC agus an ghrúpa comhfhreagrach Rust, agus cuir achoimre amach:

```bash
bun ./hix/bench/script/run.js
```

## Táscairí meastóireachta

- `frame_encode_16` / `frame_encode_into_16`: códú neamhspleách frámaí freagartha i mbaitsc agus códú trí bhufar a athúsáid
- `frame_decode_16` / `frame_decode_view_16`: déchódú iomlán frámaí freagartha i mbaitsc agus trasnú radharc gan chóipeáil
- `call_li_roundtrip_8`: códú/déchódú `icode` iarratais bhaisc `CallLi` agus dul ar ais chun bailíochtú na bparaiméadar a dhéanamh
- `b64url_roundtrip_64`: toradh códú/déchódú base64url do Chóicí gléine
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: seoladh ceann go ceann d'ghaol amháin aonair, d'iarramh bhaisc chomhuaineacha agus d'íosclúdach sruthaithe ón bhfreastalaí
- `cookie_i_existing`: an t-am a thógann líne RPC iomlán le meánchúrsóir `CookieI` suite agus Cóicí gléine bailí á iompar
