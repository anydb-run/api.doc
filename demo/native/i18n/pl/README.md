# demo/native

Natywne wejście backendu HTTP dla przykładowej aplikacji, oferujące routowanie binarnych interfejsów RPC, punkt końcowy weryfikacji captcha oraz obsługę parametrów operacyjnych natywnego procesu (bez hostowania plików statycznych).

Podczas uruchamiania usługa wywołuje [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) w celu zarejestrowania haków diagnostycznych, dzięki czemu w środowisku natywnym uruchamiana jest identyczna logika wykrywania awarii i przełączania awaryjnego dla PostgreSQL oraz Valkey, co w [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Do integracyjnego testowania frontendu (np. `Captcha.hix`) uruchom `bun dev` w katalogu `~/rs/any/webc` i użyj wraz z niniejszą usługą backendową, która domyślnie nasłuchuje na porcie `18762`.

## Elementy konfiguracji

Adres nasłuchu oraz docelowe połączenie backendu można kontrolować za pomocą zmiennych środowiskowych:

- `HOST` i `PORT`: host i port nasłuchu, domyślnie `127.0.0.1` i `18762`

- `PG_URL` i `VK_URL`: opcjonalne ciągi połączeń PostgreSQL / Valkey, obsługujące wiele adresów węzłów równorzędnych oddzielonych przecinkami

- `REUSE_PORT` i `PIN_CPU`: przełącznik ponownego użycia portu oraz numer rdzenia CPU do przypisania

- `CTRL_UDS` i `READY_FILE`: ścieżka gniazda kontrolnego oraz plik powiadomienia o gotowości portu, służące skryptom testowym do synchronicznego oczekiwania na uruchomienie usługi

## Budowanie i testowanie

```sh
# Skompiluj i uruchom natywny backend (domyślnie nasłuchuje na http://127.0.0.1:18762)
moon run --target native demo/native

# Uruchomienie testów end-to-end obejmujących demo/native oraz demo/cf
bun test ./demo/test.js
```
