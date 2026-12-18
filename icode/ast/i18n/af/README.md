# icode/ast

`anydb/icode` se kernbiblioteek vir sintaksisanalise en kodegenerering, wat deur `icode-gen` en pasgemaakte kodegenereringstools aangeroep word.

## Kernkoppelvlakke

- `generate(source, icode_alias?)`: Onleed die `#icode.*`-strukture en -enumerasies in die bronkodestring en gee die gegenereerde MoonBit-bronkode terug; indien die bronkode geen `#icode.*`-merke bevat nie, gee `None` terug; gooi `GenError` wanneer sintaktiese of eienskapsfoute voorkom
- `GENERATED_HEADER`: Konstante wat die eerste reël van die gegenereerde lêer aandui (`// Gegenereer deur icode-gen. MOENIE WYSIG NIE.\n`)
- `GenError`: Enumerasie vir kodegenereringsfoute (`ParseFailed`, `InvalidAttr`, `UnsupportedType`)
