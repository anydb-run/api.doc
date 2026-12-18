# demo/native

Kituo cha asili cha HTTP cha nyuma cha programu ya mfano, kinachotoa utejaaji wa vifaa vya RPC vya binary, kiungo cha msimbo wa uthibitishaji, na ushirikiana wa vigezo vya uendeshaji wa mchakato wa asili (hakiwekei faili zisizobadilika).

Huduma inaita [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) wakati wa kuhamasishwa kusanifisha kama kama ya uchambuzi, hivyo mazingira ya asili yatekeleze mantiki ya uchambuzi wa kubadilisha kosa ya PostgreSQL na Valkey sawa na ile ya [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf)。**

Kwa ajili ya upangaji pamoja wa mbele (kama `Captcha.hix`), tafadhali izindue `bun dev` katika `~/rs/any/webc`, ukishirikisha huduma hii ya nyuma inayosikiliza kwenye kiungo cha `18762` kwa kawaida.

## Vipengele vya usanifu

Idhibiti anwani ya kusikiliza na lengo la muunganisho wa nyuma kupitia vigezo vya mazingira:

- `HOST` na `PORT`: host na kiungo cha kusikiliza, kwa kawaida `127.0.0.1` na `18762`

- `PG_URL` na `VK_URL`: mifuatano ya muunganisho wa PostgreSQL / Valkey inayoweza kuchaguliwa，inayounga mkono anwani nyingi za nodi zinazolingana zilizotenganishwa kwa koma

- `REUSE_PORT` na `PIN_CPU`: swichi ya kutumia tena bandari na nambari ya kufungamisha CPU kwenye kiini

- `CTRL_UDS` na `READY_FILE`: njia ya soketi ya udhibiti na faili ya taarifa ya ukamilifu wa huduma，ili skripti za majaribio zisubiri kwa usawa hadi huduma ihamishwe

## Ujenzi na majaribio

```sh
# Tafsiri na kuanzisha huduma ya nyuma ya asili (kwa kawaida husikiliza http://127.0.0.1:18762)
moon run --target native demo/native

# Kuendesha majaribio ya mwisho-kwa-mwisho yanayofunza demo/native na demo/cf
bun test ./demo/test.js
```
