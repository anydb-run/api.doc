# hix/gen

`hix` RPC kodo generatorius, automatiškai generuojantis iš serverio API šaltinio kodo MoonBit maršrutų paskirstymo kodą ir frontendo JS/TS kvietimų stubus.

Nuskaitydamas nurodytame kataloge esančius MoonBit `pub async fn` sąsajus ir `#icode._` duomenų tipus, automatiškai priskiria ir išsaugo stabilius skaitmeninius funkcijų ID (išsaugo ištrintų funkcijų užpildus), taip pat sukuria `icode` koduotojus ir dekoduotojus, serverio `RpcHandler` adapterį bei frontendo tipų deklaracijas.

Serverio paleidimo laiką žr. [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), protokolo apibrėžimą žr. [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Paleidimo būdas

Šis įrankis kuriamas ir veikia tik Native tikslui; nuskaitymo katalogas ir išvesties kelias nurodomi komandinės eilutės parametrais:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Dažniausiai naudojamų komandinės eilutės parametrų aprašymas:

- `--api <dir>`: skenuojamų API grupių pagrindinis katalogas, pagal nutylėjimą – `api`
- `--gen <dir>`: generuojamo MoonBit paskirstymo kodo išvesties katalogas, pagal nutylėjimą – `gen`
- `--js <dir>`: generuojamo JS ir `.d.ts` klientinio kodo katalogas, pagal nutylėjimą – `web/ui`
- `--pkg-prefix <mod/path>`: visiškas API grupės paketo modulio priešdėlis (privalomas, pvz., `anydb/api/demo/app/api`)
- `--write-pkg`: priverstinai perrašo `<gen>/moon.pkg` (pagal nutylėjimą failas kuriamas tik jei jo nėra)
- `-h` / `--help`: rodo komandinės eilutės naudojimo informaciją

## Skenavimo taisyklės ir generuojami failai

### Atpažįstamų parametrų paskirtys

Generatorius pagal `pub async fn` parametrų tipus automatiškai įterpia paleidimo aplinką arba dekoduoja perduodamus parametrus:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: įterpia užklausos aplinką bei atsakymo antraščių/Cookie rašymo valdiklius (deklaravus `SetCookie` arba `SetHeader`, automatiškai pažymima `writes_head: true`)
- `@core.StreamTx[T]`: pažymi funkciją kaip srautinį galinį tašką (`is_stream: true`) ir apgaubia srauto siuntėją
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: pagal poreikį įterpia asinchroninius duomenų išgavimo įrankius ir generuoja atitinkamus frontendo autentifikavimo arba CAPTCHA susiejimus
- Kiti įprasti parametrai: apdorojami kaip perduodami įvesties parametrai, jiems generuojami atitinkami `icode` dekoduotojai

### Generuojamų failų aprašymas

- `<api>/<group>/*.icode.mbt`: API šaltinio kode pažymėtiems `#icode._` tipams generuojami koduotojai ir dekoduotojai
- `<gen>/func.mbt`: išsaugomos `FUNC_<GROUP>_<FUNC>` konstantų atitikmenos ir istoriniai `// removed: ...` užpildai
- `<gen>/<group>.mbt` ir `<gen>/<group>.icode.mbt`: kiekvienos grupės `RpcHandler` implementacijos, paslaugos konstruktoriai bei kelių parametrų dekoduotojai
- `<gen>/mount.mbt` ir `<gen>/moon.pkg`: vienu veiksmu visus `PUT /<group>` maršrutus prijungianti `mount` funkcija ir paketo priklausomybių sąrašas
- `<js>/<Group>.hix/api.js` ir `api.d.ts`: pagal grupes generuojami frontendo `icode` kodavimo ir dekodavimo bei kvietimų sąsajos
