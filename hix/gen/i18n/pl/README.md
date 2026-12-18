# hix/gen

Generator kodu RPC `hix`, który automatycznie generuje kod dystrybucji routingowej w MoonBit oraz szkielety wywołań JS/TS po stronie frontendu na podstawie kodu źródłowego API serwera.

Skanuje interfejsy `pub async fn` oraz typy danych `#icode._` w podanym katalogu, automatycznie przydziela i utrwala stabilne numeryczne identyfikatory funkcji (zachowując placeholdery usuniętych funkcji), a jednocześnie generuje enkodery/decodery `icode`, adapter `RpcHandler` po stronie serwera oraz deklaracje typów po stronie frontendu.

Implementację czasu uruchomienia serwera opisano w [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), a definicję protokołu w [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Sposób uruchamiania

Narzędzie działa wyłącznie przy budowaniu dla celu Native; katalog skanowania oraz ścieżkę wyjściową określa się za pomocą argumentów wiersza poleceń:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Opis najczęściej używanych argumentów wiersza poleceń:

- `--api <dir>`: główny katalog grupy API do przeskanowania, domyślnie `api`
- `--gen <dir>`: katalog wyjściowy generowanego kodu dystrybucji w MoonBit, domyślnie `gen`
- `--js <dir>`: katalog generowanego kodu klienta JS oraz plików `.d.ts`, domyślnie `web/ui`
- `--pkg-prefix <mod/path>`: pełny prefiks modułu pakietu grupy API (wymagany, np. `anydb/api/demo/app/api`)
- `--write-pkg`: wymusza nadpisanie `<gen>/moon.pkg` (domyślnie tworzony wyłącznie wtedy, gdy plik nie istnieje)
- `-h` / `--help`: wyświetla opis użycia wiersza poleceń

## Konwencje skanowania i produkty

### Rozpoznawane role parametrów

Generator na podstawie typów parametrów `pub async fn` automatycznie wstrzykuje kontekst czasu uruchomienia lub dekoduje parametry przesyłane sieciowo:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: wstrzykuje kontekst żądania oraz uchwyty do zapisywania nagłówków/Cookie w odpowiedzi (deklaracja `SetCookie` lub `SetHeader` automatycznie ustawia `writes_head: true`)
- `@core.StreamTx[T]`: oznacza funkcję jako punkt końcowy strumieniowy (`is_stream: true`) i opakowuje nadawcę strumieniowego
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: w razie potrzeby wstrzykuje asynchroniczne ekstraktory i generuje odpowiadające im powiązania uwierzytelniania lub kodu weryfikacyjnego po stronie frontendu
- Pozostałe parametry standardowe: obsługiwane jako parametry wejściowe przesyłane sieciowo, dla których generowany jest odpowiedni dekoder `icode`

### Opis generowanych plików

- `<api>/<group>/*.icode.mbt`: generuje enkodery/decodery dla typów oznaczonych w kodzie źródłowym API jako `#icode._`
- `<gen>/func.mbt`: utrwala mapowanie stałych `FUNC_<GROUP>_<FUNC>` oraz historyczne komentarze zastępcze `// removed: ...`
- `<gen>/<group>.mbt` oraz `<gen>/<group>.icode.mbt`: implementacje `RpcHandler`, konstruktory usług i dekodery wieloparametrowe dla poszczególnych grup
- `<gen>/mount.mbt` oraz `<gen>/moon.pkg`: funkcja `mount`, która jednym wywołaniem montuje wszystkie trasy `PUT /<group>`, oraz lista zależności pakietu
- `<js>/<Group>.hix/api.js` oraz `api.d.ts`: generowane według grup frontendowe enkodery/decodery `icode` oraz interfejsy wywołań
