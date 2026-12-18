# captcha

Biblioteka do generowania i weryfikacji captcha z dynamicznymi cząsteczkami światła, obsługująca cele Native, Wasm, Wasm-GC oraz JS.

Obraz wyzwania jest renderowany jako dynamiczna animacja WebP. Wewnętrznie wykorzystuje [webp](https://github.com/anydb-run/api/tree/main/webp) do kodowania animacji ze stratami, a za pomocą [blake3](https://github.com/anydb-run/api/tree/main/blake3) deterministycznie wyprowadza klucze oraz generuje strumień pseudolosowy WyRand, aby zapewnić zgodność obszarów trafień bez stanu z implementacją w Rust na poziomie każdej współrzędnej.

## Przykłady użycia

Importuj w pliku `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generuj captcha, renderuj podpowiedzi interaktywne, asynchronicznie zapisuj dane w pamięci trwałej oraz weryfikuj kliknięcia użytkownika:

```moonbit
// Sposób oparty na czystej funkcji bez operacji I/O (odpowiedni, gdy host samodzielnie zarządza asynchronicznym zapisem)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Host asynchronicznie zapisuje dane do magazynu, a podczas weryfikacji atomowo usuwa seed, po czym sprawdza współrzędne kliknięć
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Sposób z asynchronicznym Store (obsługuje wstrzymywanie korytin i podłączanie do backendowego magazynu)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generuje wyzwanie i asynchronicznie zapisuje je w store (z czasem wygaśnięcia na poziomie sekund ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips zawiera uporządkowane grafiki podpowiedzi w formacie SVG, a ch.rounds[0].webp — strumień bajtów dynamicznego WebP

// Podczas weryfikacji uruchamiane jest atomowe usunięcie seed (del(seed)), a po pomyślnej weryfikacji seed jest unieważniany
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Użyj niezależnych funkcji do wyznaczenia obszarów trafień lub wygenerowania pojedynczej rundy wyzwania:

```moonbit
// Wyznacza jedynie punkty weryfikacji, bez renderowania obrazu
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Samodzielnie renderuje grafikę interaktywną i dynamiczny WebP dla określonej rundy
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Opis interfejsu

### Kontrakt asynchronicznego magazynu

- `Store`: charakterystyka asynchronicznego magazynu stanu pojedynczego wyzwania dla korytin, zawierająca `async fn put(Self, Bytes, ttl_s~ : Int32)` (zapisuje seed i czas wygaśnięcia w sekundach) oraz `async fn del(Self, Bytes) -> Bool` (atomowo usuwa seed i zwraca informację, czy był on prawidłowy)
- `MemStore(max_entries?, now_ms?)`: referencyjna implementacja `Store` mapowanego w pamięci, obsługująca maksymalną liczbę wpisów oraz niestandardowe wywołania zwrotne zegara

### Punkty wejściowe do generowania i weryfikacji

- `Config` / `Config::default()`: konfiguruje szerokość i wysokość płótna, jakość kodowania, czas wygaśnięcia, liczbę rund oraz tolerancję trafienia
- `create_challenge(cfg, salt, seed)`: czysta funkcja bez operacji I/O, generująca `Challenge` zawierającą wszystkie rundy
- `verify_clicks(cfg, salt, seed, clicks)`: czysta funkcja bez operacji I/O, weryfikująca współrzędne kliknięć i status trafień w okręgach bez dodatkowych alokacji
- `Captcha(store, salt, config?)`: wiąże wdrożony salt `salt`, opcjonalną konfigurację `Config` oraz backend magazynu, a także weryfikuje parametry
- `Captcha::create_with_seed(seed)`: asynchronicznie generuje `Challenge` i zapisuje ją w `store` za pomocą `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: uruchamia atomowe wywołanie `del(seed)` w celu zużycia seeda i weryfikuje współrzędne kliknięć
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: zwraca wszystkie `Target` (środki okręgów i promienie trafień) zgodnie z deterministycznym algorytmem układu oraz sprawdza, czy dana współrzędna znajduje się w obszarze trafienia
- `generate_round(cfg, salt, seed, round_idx)`: samodzielnie renderuje obraz pojedynczej rundy `Round` oraz podpowiedź SVG

### Stałe i błędy

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: ograniczenia dotyczące długości saltu i seeda, domyślnego czasu wygaśnięcia, domyślnej maksymalnej liczby buforowanych seedów oraz maksymalnej liczby rund
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)` — obsługuje metodę `message()`

## Projekt architektury

- Deterministyczne wyprowadzanie kryptograficzne: wykorzystuje `hash_uint64_block` z [blake3](https://github.com/anydb-run/api/tree/main/blake3) do wyprowadzania seedów bez alokacji w rejestrach skalarnej jednostki, a w połączeniu z `WyRand` zapewnia zgodność współrzędnych trafień między różnymi backendami
- Tło z rozproszonym światłem i przetwarzanie wsadowe cząsteczek: rozmieszczenie cząsteczek wykorzystuje tablicę struktur z preobliczonymi składowymi faz sinusoidalnych i kosinusoidalnych. Backend Native przyspiesza rysowanie tła z rozproszonym światłem oraz bezrozgałęzienne antyaliasingowanie plamek światła dla ARM64 NEON i x86_64 AVX2 za pomocą rozszerzeń C/SIMD; pozostałe backendy uruchamiają ścieżki skalarne lub SWAR i odfiltrowują niewidoczne obszary na podstawie prostokątów otaczających

## Ocena wydajności

${ ./bench.md }

Konfigurację programu benchmarkowego i analizy czasu wykonania znajdziesz w [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
