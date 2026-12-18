# demo/db

Biblioteka adaptacyjna do wykrywania baz danych i pamięci podręcznej dla celów docelowych `native`, `wasm` oraz `wasm-gc`, służąca do eliminacji powielającego się kodu połączeń między lokalnymi usługami wiersza poleceń a punktami wejściowymi funkcji brzegowych.

Rejestruje implementacje nawiązywania połączeń i wykrywania węzłów-odpowiedników dla PostgreSQL oraz Valkey w [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), dzięki czemu główny pakiet biznesowy pozostaje bez zależności od klientów baz danych.

## Użycie i interfejs

Po zaimportowaniu do pliku `moon.pkg` pakietu punktu wejściowego hosta, wystarczy zarejestrować raz podczas uruchamiania usługi:

```moonbit
// Zarejestruj hooki do wykrywania baz danych i pamięci podręcznej podczas inicjalizacji usługi
@demo_db.register()

// Można również bezpośrednio przekazać ciąg połączeń (obsługujący oddzielone przecinkami adresy wielu węzłów-odpowiedników) w celu przeprowadzenia wykrywania
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Konwencja wartości zwracanych przez interfejs:

- Gdy dane wejściowe są puste lub zawierają wyłącznie puste elementy, zwracane jest `"skipped"`

- Kolejno analizuje wszystkie węzły-odpowiedniki i wywołuje `@pg.PeerClient::connect` (wykonuje `SELECT version()`) lub `@vk.PeerClient::connect` (wykonuje `@vk.ping`); gdy pierwszy węzeł jest niedostępny, automatycznie przełącza się na kolejny

- W przypadku sukcesu zwracane jest `"ok: <tekst zwrócony przez serwer>"`, a w przypadku niepowodzenia — `"err: <wiadomość o błędzie>"`

Dodatkowe parametry połączenia (takie jak TLS, limity czasu i uwierzytelnianie) są ponownie wykorzystywane z parserów URI bibliotek [pg](https://atomgit.com/anydb/api/tree/main/pg) oraz [vk](https://atomgit.com/anydb/api/tree/main/vk).
