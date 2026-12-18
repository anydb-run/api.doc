# hix/captcha/vk

Cùl-stòr sìl cead-cligeadh gun staid stèidhichte air Redis / Valkey.

Cuir am feart `Store` aig [captcha](https://github.com/anydb-run/api/tree/main/captcha) an gnìomh, sgrìobh sìol hacsadheamach nan dùbhlan a chaidh an toirt seachad gu Valkey no Redis mar iuchraichean le TTL, agus dèan sguabadh atamach nuair a thathar a’ dearbhadh gus ath-chluich a chasg; freagarrach airson seirbheisean ioma-eisimpleir agus cleachdadh gun staid Cloudflare Workers.

Faic [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) airson meadhan-bhog nan ceadan-cligeadh agus còmhdach a’ phròtacail loidhne, agus faic [vk](https://github.com/anydb-run/api/tree/main/vk) airson teachdaire Valkey.

## Eisimpleir cleachdaidh

Cuir a-steach ann an `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Cuir seachad eisimpleir teachdaire sam bith a chuireas `@vk_client.Executor` an gnìomh gus an stòr a thogail agus a cheangal ri seirbheis nan ceadan-cligeadh:

```moonbit
// Tog an stòr le teachdaire Valkey no teachdaire Peer (’s e "cap:" an ro-ràdh iuchair àbhaisteach)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Mìneachadh nan eadar-aghaidhean

- `VkCaptchaStore(exec, prefix?)`: Tog stòr ceadan-cligeadh stèidhichte air `@vk_client.Executor`, ’s e `"cap:"` an ro-ràdh iuchair àbhaisteach
- `Store::put(seed, ttl_s~)`: Cuir `SET <prefix><hex_seed> 1 EX <ttl_s>` an gnìomh gus an sìol a tha ri dhearbhadh a sgrìobhadh
- `Store::del(seed)`: Cuir `DEL <prefix><hex_seed>` an gnìomh gus an sìol a chaitheamh agus till a bheil e ann no nach eil; thèid mì-rian sam bith ann an còmhdhail no pròtacal bhon bhun-ìre a thionndadh gu `StoreError`
