# hix/captcha/vk

Cúlra stórála gan staid do shíolta deimhnithe cliceáil bunaithe ar Redis / Valkey.

Cuir i bhfeidhm saintréith `Store` [captcha](https://github.com/anydb-run/api/tree/main/captcha), agus scríobh síolta heicseadeciméadacha na ndúshlán eisithe mar eochair le TTL isteach in Valkey nó Redis; le linn fíoraithe, déan scriosadh adamhach chun athsheoladh a chosc. Oiriúnach do sheirbhísí ilinsití agus d’fhorghníomhuithe gan staid le Cloudflare Workers.

Féach [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) le haghaidh meánbhaineadóir an deimhnithe agus an phacáistiú prótacail líne, agus féach [vk](https://github.com/anydb-run/api/tree/main/vk) le haghaidh cliant Valkey.

## Sampla úsáide

Iompórtáil isteach i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Cuir isteach aon chás cliant a chomhlíonann `@vk_client.Executor` chun an stóras a thógáil agus é a nascadh leis an tseirbhís deimhnithe:

```moonbit
// Tóg an stóras le cliant Valkey nó le cliant Peer (is é "cap:" an réimse eochair réamhshocraithe)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Cur síos ar an gcomhéadan

- `VkCaptchaStore(exec, prefix?)`: Tóg stóras deimhnithe bunaithe ar `@vk_client.Executor`; is é `"cap:"` an réimse eochair réamhshocraithe
- `Store::put(seed, ttl_s~)`: Rith `SET <prefix><hex_seed> 1 EX <ttl_s>` chun an síol atá le fíorú a scríobh
- `Store::del(seed)`: Rith `DEL <prefix><hex_seed>` chun an síol a íditiú agus a chur in iúl an raibh sé ann; déantar aon earráid iompair nó prótacail ag an leibhéal íochtarach a thiontú go `StoreError`
