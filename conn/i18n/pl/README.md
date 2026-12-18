# conn

Wspólny silnik połączeń bazowych dla PostgreSQL i Valkey, oferujący pełnodupleksowy potok Leader-Follower z mikrogrupowaniem i łączeniem, bufor połączeń z pojedynczym nawiązywaniem na podstawie klucza oraz ograniczoną pulę połączeń semaforowych.

Odczyt i zapis na gniazdach pełnodupleksowych, asynchroniczne łączenie zapisów, masowe zatwierdzanie za pomocą `@rt.pause()`, dekodowanie i dystrybucja odpowiedzi Leader-Follower, pomijanie anulowanych żądań współbieżnych oraz wyłączne bramkowanie transakcji zebrane są w jednym pakiecie, dzięki czemu klient protokołu wyższego poziomu koncentruje się na analizie ramek i warstwie semantycznej. Podstawowy bufor odczytu ze zsuwanym strumieniem `ReadBuf` znajduje się w [buf](https://github.com/anydb-run/api/tree/main/buf).

## Przykład użycia

Importuj w `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Zbuduj uniwersalny potok pełnodupleksowy na bazie adaptera warstwy transportowej i kodowania protokołu, a następnie współdzielaj połączenia w puli na podstawie adresu węzła:

```moonbit
// Dopasuj strumień ramek żądań i odpowiedzi za pomocą Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Wykonuj współbieżnie w trybie pełnodupleksowym; wewnętrznie automatycznie łącz sąsiednie żądania w mikrogrupy przed zapisem
let reply = pipe.execute(wire_bytes, req)

// Buforuj połączenia według adresu; przy współbieżnym pierwszym nawiązaniu automatycznie scalaj w pojedyncze połączenie
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Projekt i wydajność

- Łączenie zapisów w mikrogrupach: pod bramką wzajemnego wykluczenia zapisu najpierw buforuj ramki do wysłania i użyj `@rt.pause()`, aby oddać bieżący fragment harmonogramu mikrozadań, scalając komunikaty przesłane przez współbieżne korutyny w tej samej rundzie w jeden zapis. Górna granica jest ograniczona przez `WRITE_COALESCE_LIMIT`, co zmniejsza liczbę wywołań systemowych i interakcji z runtime'em na granicy.
- Konwergencja odczytu Leader-Follower: w tym samym momencie tylko jedna korutyna-lider odczytuje strumień transportowy, kolejno przekazując dane żądaniom na czele kolejki lub pomijając anulowane żądania. Przed zakończeniem lub wyjściem budzi następnego oczekującego, co zapobiega rywalizacji odczytu i rozregulowaniu potoku.
- Bramkowanie wyłączności transakcji: `with_exclusive` blokuje kolejne zwykłe żądania współbieżne, aż transakcja lub operacja zbiorcza się zakończy, zapobiegając wniknięciu zapisów innych korutyn w strumień transakcyjny.

## Opis interfejsu

### Adapter protokołu i potok pełnodupleksowy

- `Codec[Req, Resp]` i `StepResult[Resp]`: za pomocą `feed`, `step` i `on_fatal` rozdzielenie przetwarzania fragmentów danych binarnych od określenia ukończenia żądania; `StepResult` zawiera `NeedMore`, `Done(Resp)` i `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: tworzy pełnodupleksowy potok połączenia
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: przesyłają wycinek bajtów lub zapisują bezpośrednio do współdzielonego `@buf.ByteBuf` i czekają na odpowiedź
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: bramkowanie wyłączności transakcji, jednorazowe pobieranie i przesyłanie ramek oraz oczekiwanie na zwolnienie kolejki zapisu
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: sprawdzanie stanu potoku i konwergencja awaryjna

### Pula połączeń i klasyfikacja błędów

- `Pool(is_closed~, close_conn~, closed_error~)`: pula połączeń z pojedynczym nawiązywaniem i współdzieleniem na podstawie klucza, oferująca `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()` i `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: ograniczona pula połączeń z pożyczaniem i zwracaniem oparta na semaforze, obsługująca sprawdzanie stanu przy zwrocie oraz `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` i `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): klasyfikuje błędy niższego poziomu na jednolite kategorie błędów

Kod źródłowy i testy znajdują się w [conn](https://github.com/anydb-run/api/tree/main/conn).
