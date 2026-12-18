# demo/native

Upprunalegur HTTP-inngangur bakenda sýnisforritsins, sem býður upp á beiningu fyrir tvíundar-RPC-viðmót, staðfestingarkóðaendapunkta og stuðning við rekstrar- og viðhaldsbreytur upprunalegs ferlis (hýsir ekki kyrrstæðar skrár).

Þegar þjónustan er ræst er [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) kallað til að skrá greiningartengil, þannig að í upprunalegu umhverfi keyri söm PostgreSQL- og Valkey-greiningarröð fyrir bilunarskipti og í [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Fyrir samstillingu og prófanir framenda (t.d. `Captcha.hix`) skal keyra `bun dev` í `~/rs/any/webc` og nota það samhljóða þessari bakendaþjónustu sem hlustar sjálfgefið á gátt `18762`.

## Stillingar

Stýrið hlustunarfangi og tengimarkmiði bakenda með umhverfisbreytum:

- `HOST` og `PORT`: hlustunarþjónn og gátt, sjálfgefið `127.0.0.1` og `18762`

- `PG_URL` og `VK_URL`: valfrjálsar PostgreSQL-/Valkey-tengingarrásir, sem styðja fleiri jafngilda hnúta aðskilda með kommum

- `REUSE_PORT` og `PIN_CPU`: af- og virkjunarendurnýting hafnar og númer kjarna sem CPU er bundin við

- `CTRL_UDS` og `READY_FILE`: slóð stýrihlaupahúss og skrá til að tilkynna um tilbúna höfn, sem prófunarskriftur nota til að bíða samhliða eftir að þjónustan ræmist

## Smíði og prófanir

```sh
# Smíðið og ræsið upprunalega bakendann (hlustar sjálfgefið á http://127.0.0.1:18762)
moon run --target native demo/native

# Keyra heildstæðar prófanir sem ná yfir demo/native og demo/cf
bun test ./demo/test.js
```
