# hix/captcha

Vmesnik in ovoj za linijski protokol za klikanje CAPTCHA, namenjen strežniku `hix` RPC.

Po priklopu HTTP usmerjevalnega vmesnika samodejno obdeluje pošiljanje nalog na `POST /captcha`, ob klicu funkcije `extract_captcha` v obdelovalni funkciji RPC pa iz razširjene podatkovne enote množičnega zahtevka dekodira uporabnikove koordinate klikov, pokliče spodnjo plast preverjanja ter ob neuspehu ali manjkajočem odgovoru samodejno pošlje novo nalogo in okvir stanja `Captcha`.

Spodnji mehanizem delčkovnega preverjanja CAPTCHA si oglejte v [captcha](https://github.com/anydb-run/api/tree/main/captcha), stanjsko shranjevanje semen na osnovi Valkey/Redis pa v [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Primer uporabe

Uvoz v `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Priklopite vmesnik za CAPTCHA in izvedite ekstrakcijo ter preverjanje na zaščiteni končni točki RPC:

```moonbit
// Inicializirajte spodnjo instanco CAPTCHA in priklopite vmesnik (privzeto posluša POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// V RPC vmesniku, ki zahteva preverjanje človek/stroj, pokličite izvlečnik
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Opis vmesnikov

### Vmesnik in izvlečnik

- `DEFAULT_CAPTCHA_PATH`: privzeta pot usmerjanja za generiranje izzivov `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: največje dovoljeno število bajtov v razširjeni podatkovni enoti odgovora o kliku
- `CaptchaLayer(cap, path?)`: implementira `@srv.Layer`, prestreza `POST <path>`, vrne izziv, kodiran z `icode`, in nastavi `Cache-Control: no-store`, hkrati pa spodnjemu RPC vbrizga zaledje za preverjanje
- `Captcha()`: tip oznake za uspešno preverjanje CAPTCHA
- `extract_captcha(ctx)`: iz `ctx.captcha_answer()` dekodira odgovor o kliku in ga preveri (v isti seriji se preveri le enkrat); če odgovor manjka ali preverjanje ne uspe, ustvari nov izziv in vrže `Status(Captcha, ...)` s kodirano podatkovno enoto

### Linijski protokol in pomočniki za kodiranje

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: ovoj za seme CAPTCHA z fiksno dolžino 16 bajtov
- `WireKind` / `WireRound` / `WireChallenge`: strukture linijskega protokola za izzive, usklajene s sprednjo komponento `Captcha.hix`, ki podpirajo `icode_encode()` in `icode_decode(bytes, limit?)`
- `ClickAnswer`: struktura odgovora, ki jo pošlje sprednja komponenta in vsebuje `seed` ter polje koordinat `clicks`
- `encode_challenge(ch)`: pretvori `@captcha.Challenge` v `WireChallenge` in ga kodira v bajte
- `decode_click_answer(bytes)`: dekodira odgovor odjemalca in vrne `(seed, Array[@captcha.Click])`
