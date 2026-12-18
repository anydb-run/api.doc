# captcha

Biblioteca de xeración e verificación de captchas de partículas de luz con selección por clic; compatible cos obxectivos Native, Wasm, Wasm-GC e JS.

A imaxe do desafío représase como unha animación WebP dinámica; internamente depende de [webp](https://github.com/anydb-run/api/tree/main/webp) para a codificación de animación con perdas e usa [blake3](https://github.com/anydb-run/api/tree/main/blake3) para a derivación determinista de claves xunto cun fluxo pseudocausal WyRand, garantindo que as zonas de acerto sen estado coincidan coordada a coordada coa implementación en Rust.

## Exemplos de uso

Inscríbese en `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Xerar o captcha, renderizar as indicacións interactivas e gardar e verificar de forma asíncrona os clics do usuario:

```moonbit
// Modo de función pura sen I/O (axeitado cando o anfitrión controla el mesmo o almacenamento asíncrono)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// O anfitrión escribe no almacenamento de forma asíncrona; na verificación, elimina o seed de forma atómica e despois comprueba as coordenadas do clic
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Modo con Store asíncrono (admite suspensión de corrutinas para conectar cun almacenamento backend)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Xerar o desafío e escribilo de forma asíncrona no store (con tempo de caducidade en segundos mediante ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips son as figuras de indicación SVG ordenadas; ch.rounds[0].webp é o fluxo de bytes WebP dinámico

// Na verificación, desencadea o consumo atómico mediante del(seed); despois de validar, revoga o seed
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Usar funcións independentes para deducir a zona de acerto ou xerar un desafío dunha soa ronda:

```moonbit
// Só deduce os puntos de verificación, sen renderizar a imaxe
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderiza por separado as figuras interactivas e o WebP dinámico dunha ronda concreta
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Descrición da interface

### Contrato de almacenamento asíncrono

- `Store`: trazo de almacenamento asíncrono de corrutina para o estado dun desafío dunha soa vez; inclúe `async fn put(Self, Bytes, ttl_s~ : Int32)` (escribir o seed e o tempo de caducidade en segundos) e `async fn del(Self, Bytes) -> Bool` (eliminar de forma atómica e devolver se o seed era válido)
- `MemStore(max_entries?, now_ms?)`: implementación de referencia dun `Store` baseado en mapeo de memoria, compatible cun límite máximo de entradas e cunha devolución de chamada personalizada do reloxo

### Puntos de entrada de xeración e verificación

- `Config` / `Config::default()`: configurar a anchura e altura do lenzo, a calidade de codificación, o tempo de caducidade, o número de rondas e a tolerancia de acerto
- `create_challenge(cfg, salt, seed)`: función pura sen I/O que xera un `Challenge` que contén todas as rondas
- `verify_clicks(cfg, salt, seed, clicks)`: función pura sen I/O que verifica as coordenadas dos clics e o estado de acerto nos dominios circulares sen asignacións adicionais
- `Captcha(store, salt, config?)`: vincula o valor de sal de implementación `salt`, unha configuración opcional `Config` e o backend de almacenamento, e valida os parámetros
- `Captcha::create_with_seed(seed)`: xera de forma asíncrona un `Challenge` e escríbeo no `store` mediante `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: desencadea unha chamada atómica de consumo mediante `del(seed)` e verifica as coordenadas dos clics
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: devolve todos os `Target` (centro e radio de acerto) segundo un algoritmo determinista de disposición e determina se as coordenadas acertan
- `generate_round(cfg, salt, seed, round_idx)`: renderiza por separado a imaxe dunha `Round` e as súas indicacións SVG

### Constantes e erros

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: restricións sobre o tamaño do sal, o tamaño do seed, o tempo de caducidade predeterminado, o número máximo predeterminado de seeds en caché e o número máximo de rondas
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; ofrece o método `message()`

## Deseño arquitectónico

- Derivación criptográfica determinista: úsase `hash_uint64_block` de [blake3](https://github.com/anydb-run/api/tree/main/blake3) para derivar o seed sen asignacións dentro dos rexistros escalares; combínase con `WyRand` para garantir que as coordenadas de acerto sexan iguais entre backends
- Fondo de luz celeste e procesamento por lotes de partículas: a distribución das partículas precalcula os compoñentes de fase do seno e do coseno nunha array de estruturas; no backend Native, as extensións C/SIMD aceleran a representación da luz celeste e a superposición sen ramificacións dos focos mediante ARM64 NEON e x86_64 AVX2; os demais backends executan rutas escalares ou SWAR e eliminan as zonas invisibles segundo a caixa envolvente

## Avaliación do rendemento

${ ./bench.md }

O programa de referencia e a configuración de perfilado de tempos atópanse en [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
