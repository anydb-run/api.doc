# icode/ast

Jadrová knižnica syntaktickej analýzy a generovania kódu pre `anydb/icode`, určená pre `icode-gen` a vlastné nástroje na generovanie kódu.

## Hlavné rozhrania

- `generate(source, icode_alias?)`: analyzuje štruktúry a výčty `#icode.*` v reťazci zdrojového kódu a vráti vygenerovaný zdrojový kód MoonBit; ak zdrojový kód neobsahuje značky `#icode.*`, vráti `None`; pri syntaktických alebo atribútových chybách vyhodí `GenError`
- `GENERATED_HEADER`: konštanta identifikujúca prvý riadok vygenerovaného súboru (`// Vygenerované icode-gen. NEMENIŤ.\n`)
- `GenError`: výčet chýb generovania kódu (`ParseFailed`, `InvalidAttr`, `UnsupportedType`)
