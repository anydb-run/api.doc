# icode-gen

Uirlis líne-ordaithe gineadh cód statach do `anydb/icode`, bunaithe ar an tsintéis oifigiúil `moonbitlang/parser` chun airíonna seachtracha `#icode.*` a pharsáil agus cód códaithe agus díchódaithe gan aon athfhillteacht a ghiniúint.

## Suiteáil

```bash
moon install anydb/icode/icode-gen
```

Suiteáiltear go dtí `~/.moon/bin/icode-gen` mar rogha réamhshocraithe.

## Úsáid na líne-ordaithe

Foirceann sa bhunfhéarchomhad den tionscadal nó i bhféarchomhad sonraithe:

```bash
# Scán an fhéarchomhad reatha agus gine nó nuashonraigh `*.icode.mbt`
icode-gen

# Scán an phacáiste nó an comhad sonraithe amháin
icode-gen src/model.mbt lib/

# Seiceáil an bhfuil na comhaid ghinte is déanaí (oiriúnach do CI; aistíonn cód éalaithe neamh-nialasach má tá siad as dáta)
icode-gen --check
```

## Cumraíocht agus nótaí

Sa phasgan a úsáideann `#icode.*`, socraigh `moon.pkg` (níl aon rabhadh ag baint go ndáiríre le hairíonna uirlise seachtracha dhá chuid, agus ní gá aon rabhadh comhladóir a mhaonú):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

Leighfear `@ainmclóis` i `moon.pkg` an phacáiste go huathoibríoch ag `icode-gen` (is é `@icode` an réamhshocrú; má thógtar isteach `"anydb/icode/lib"` go díreach gan ainmclóis, úsáidfear `@lib`).

Na cineálacha agus na nótaí réimse atá ar fáil:

- `#icode._`: Gineann an códaitheoir agus an díchódaitheoir araon
- `#icode.encode` / `#icode.decode`: Gineann sé logaic chódaithe amháin nó logaic dhíchódaithe amháin (is féidir iad a chomharthaíú ar leor nó i dteannta a chéile)
- `#icode.default` (leagtha ar struchtúr nó ar fhield deireach): Cheadaíonn sé don díchódóir na réimse deiridh a bhfuil easnamh orthu a líon de réir `Default::default()` agus sean-dáta á díchódú
- `#icode.default(expr)` (leagtha ar réimse): Úsáidtear slonn réamhshocraithe saincheaptha chun an réimse atá in easnamh a thosú
- `#icode.skip`: Scipeáil seicheamhú agus dísheicheamhú an réimse seo

## Rialacha scánaíochta féarchomhaid

Ní phróiseálann `icode-gen` ach foinsechód gnáth-`.mbt`; scipeálann sé `*.icode.mbt`, `*_test.mbt` agus `*_wbtest.mbt`. Agus é ag scánú, scipeálann sé go huathoibríoch na féarchomhaid tógála, spleáchais agus i bhfolach seo thíos, agus ní leanann sé naisc shiombalachta chun earráidí de bharr naisc shleamhain a sheachaint:

- Gach féarchomhad a thosaíonn le `.` (amhail `.git`, `.mooncakes`, `.repos`, `.agents`)
- Féarchomhaid `_build`, `target`, `node_modules`, `doc`, `_tmpl` agus comhaid shiombailí deighilte `*.dSYM`
