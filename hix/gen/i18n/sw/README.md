# hix/gen

`hix` ni kizalishaji cha msimbo wa RPC; kinazalisha kwa kifedhaa msimbo wa usambazaji wa njia za MoonBit na vifaa vya kuita vya JS/TS vya mbele kutoka kwenye msimbo chanzo wa API ya upande wa seva.

Hukagua vifungo vya `pub async fn` na aina za data za `#icode._` za MoonBit katika direktori iliyotajwa, hugawia na kuhifadhi kwa kudumu vitambulisho thabiti vya namba vya vitendaji (huku ikihifadhi nafasi za vitendaji vilivyofutwa), na kuzalisha pamoja na deko ya `icode`, adapter ya `RpcHandler` ya upande wa seva, na tamko la aina za mbele.

Kwa muda wa uendeshaji wa upande wa seva, tazama [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); kwa ufafanuzi wa itifaki, tazama [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Jinsi ya Kuendesha

Zana hii inajengwa na kuendeshwa tu kwa lengo la Native; tumia vigezo vya mstari wa amri kutaja direktori ya upekuzi na njia ya pato:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Maelezo ya vigezo vya kawaida vya mstari wa amri:

- `--api <dir>`: Direktori kuu ya vikundi vya API vya kupakiwa; thamani chaguo-msingi ni `api`
- `--gen <dir>`: Direktori ya pato ya msimbo wa usambazaji wa MoonBit uliozalishwa; thamani chaguo-msingi ni `gen`
- `--js <dir>`: Direktori ya msimbo wa mteja wa JS na `.d.ts` uliozalishwa; thamani chaguo-msingi ni `web/ui`
- `--pkg-prefix <mod/path>`: Kiambishi kamili cha moduli cha kifungu cha API (lazima; kwa mfano `anydb/api/demo/app/api`)
- `--write-pkg`: Kulazimisha kuandika tena `<gen>/moon.pkg` (chaguo-msingi ni kuunda tu ikiwa faili hiyo haipo)
- `-h` / `--help`: Kuonyesha maelezo ya matumizi ya mstari wa amri

## Makubaliano ya Upekuzi na Zao

### Nafasi za Vigezo Zinazotambuliwa

Kizalishaji huingiza muktadha wa muda wa uendeshaji au hudekodi vigezo vya mtandaoni kulingana na aina za vigezo vya `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: Huingiza muktadha wa ombi pamoja na vifaa vya kuandika vya kichwa/cookie ya jibu (kuanzisha `SetCookie` au `SetHeader` huweka alama `writes_head: true` moja kwa moja)
- `@core.StreamTx[T]`: Huweka alama kwamba kitendaji ni ncha ya mtiririko (`is_stream: true`) na hufungashia mtumiaji wa mtiririko
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: Huingiza kivunja cha asinkro kulingana na hitaji na kuzalisha uhusishaji unaolingana wa uthibitishaji au msimbo wa uthibitishaji kwenye mbele
- Vigezo vingine vya kawaida: Hushughulikiwa kama vigezo vya ingizo vya mtandaoni na kuzalisha kodi inayolingana ya `icode`

### Maelezo ya Faili Zilizozalishwa

- `<api>/<group>/*.icode.mbt`: Huzalisha kodi na deko za aina zilizoashiriwa kwa `#icode._` katika msimbo chanzo wa API
- `<gen>/func.mbt`: Huhifadhi kwa kudumu uhusiano wa vigeu vya `FUNC_<GROUP>_<FUNC>` pamoja na maoni ya kihistoria ya nafasi `// removed: ...`
- `<gen>/<group>.mbt` na `<gen>/<group>.icode.mbt`: Utekelezaji wa `RpcHandler`, kijengaji wa huduma, na kodi ya kudekodi vigezo vingi kwa kila kundi
- `<gen>/mount.mbt` na `<gen>/moon.pkg`: Kitendaji cha `mount` cha kuunganisha njia zote za `PUT /<group>` kwa kitufe kimoja pamoja na orodha ya utegemezi wa kifungu
- `<js>/<Group>.hix/api.js` na `api.d.ts`: Huzalisha kwa kila kundi kodi ya mbele ya kodi na deko ya `icode` pamoja na vifungo vya kuita
