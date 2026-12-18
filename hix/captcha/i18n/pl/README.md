# hix/captcha

Middleware weryfikacji captcha za pomocą kliknięć oraz opakowanie protokołu liniowego dla serwera RPC `hix`.

Po zamontowaniu middleware'u routingu HTTP automatycznie obsługuje wysyłanie zadań pod `POST /captcha`, a gdy funkcja obsługi RPC wywołuje `extract_captcha`, dekoduje współrzędne kliknięć użytkownika z rozszerzonego ładunku żądania wsadowego, wywołuje weryfikację na poziomie bazowym i w przypadku niepowodzenia lub braku danych automatycznie wysyła nowe zadanie oraz ramkę stanu `Captcha`.

Podstawowy silnik captcha oparty na cząsteczkach: [captcha](https://github.com/anydb-run/api/tree/main/captcha), bezstanowe przechowywanie nasion oparte na Valkey/Redis: [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Przykład użycia

Import w `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Zamontowanie middleware'u captcha i pobieranie weryfikacji w chronionych punktach końcowych RPC:

```moonbit
// Inicjalizacja podstawowej instancji captcha i zamontowanie middleware'u (domyślnie nasłuchuje na POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Wewnątrz interfejsu RPC wymagającego weryfikacji człowiek-maszyna wywołanie ekstraktora
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Opis interfejsu

### Middleware i ekstraktor

- `DEFAULT_CAPTCHA_PATH`: domyślna ścieżka routingu do generowania wyzwań `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: maksymalna dozwolona liczba bajtów rozszerzonego ładunku odpowiedzi na kliknięcie
- `CaptchaLayer(cap, path?)`: implementuje `@srv.Layer`, przechwytuje `POST <path>`, zwraca wyzwanie zakodowane jako `icode` i ustawia `Cache-Control: no-store`, jednocześnie wstrzykując backend weryfikacyjny dla kolejnych warstw RPC
- `Captcha()`: typ oznaczający pomyślną weryfikację captcha
- `extract_captcha(ctx)`: dekoduje odpowiedź na kliknięcie z `ctx.captcha_answer()` i weryfikuje (w tej samej partii weryfikacja odbywa się tylko raz); w przypadku braku lub niepowodzenia weryfikacji generuje nowe wyzwanie i rzuca `Status(Captcha, ...)` z zakodowanym ładunkiem

### Pomocnicze funkcje protokołu liniowego i kodowania

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: opakowujący typ dla 16-bajtowego nasienia captcha o stałej długości
- `WireKind` / `WireRound` / `WireChallenge`: struktury protokołu liniowego dla wyzwań, zgodne z `Captcha.hix` po stronie frontendu, obsługujące `icode_encode()` oraz `icode_decode(bytes, limit?)`
- `ClickAnswer`: struktura odpowiedzi przesyłanej przez frontend, zawierająca `seed` oraz tablicę współrzędnych `clicks`
- `encode_challenge(ch)`: konwertuje `@captcha.Challenge` na `WireChallenge` i koduje do bajtów
- `decode_click_answer(bytes)`: dekoduje odpowiedź klienta i zwraca `(seed, Array[@captcha.Click])`
