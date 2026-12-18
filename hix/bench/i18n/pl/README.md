# hix/bench

Zestaw mikrobenchmarków i testów wydajności planowania end-to-end dla frameworka RPC `hix`, obejmujący kodowanie i dekodowanie protokołu liniowego, kodowanie plików cookie oraz dystrybucję równoległych żądań po stronie serwera, wraz z porównaniem z natywną implementacją referencyjną `hix` w Rust.

Główne komponenty znajdują się w [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) oraz [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Sposób uruchamiania

Uruchom benchmarki w trybie release w środowisku Native lub Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Uruchom pełny zestaw benchmarków dla środowisk Native, Wasm-GC oraz grupy kontrolnej w Rust i wygeneruj podsumowanie:

```bash
bun ./hix/bench/script/run.js
```

## Testowane metryki

- `frame_encode_16` / `frame_encode_into_16`: niezależne kodowanie pakietu ramek odpowiedzi oraz kodowanie z ponownym wykorzystaniem bufora
- `frame_decode_16` / `frame_decode_view_16`: pełne dekodowanie pakietu ramek odpowiedzi oraz iteracja po widoku bez kopiowania danych
- `call_li_roundtrip_8`: dwukierunkowy przepływ kodowania i dekodowania `icode` dla żądań zbiorczych `CallLi` wraz z walidacją parametrów
- `b64url_roundtrip_64`: przepustowość kodowania i dekodowania plików cookie urządzeń w formacie base64url
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: planowanie end-to-end pojedynczego wywołania unary, równoległych wywołań zbiorczych oraz strumieniowych pushy po stronie serwera
- `cookie_i_existing`: całkowity czas trwania pełnej ścieżki RPC z zamontowanym middleware `CookieI` i prawidłowym plikiem cookie urządzenia
