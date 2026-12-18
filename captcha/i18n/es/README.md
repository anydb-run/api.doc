# captcha

Biblioteca para generar y validar CAPTCHA mediante partículas de luz, compatible con los objetivos Native, Wasm, Wasm-GC y JS.

La imagen de desafío se renderiza como una animación WebP dinámica. Internamente, depende de [webp](https://github.com/anydb-run/api/tree/main/webp) para la codificación de animación con pérdida y utiliza [blake3](https://github.com/anydb-run/api/tree/main/blake3) para la derivación determinista de claves y el flujo pseud aleatorio WyRand, garantizando que las zonas de acierto sin estado sean idénticas a las de la implementación en Rust para cada coordenada.

## Ejemplos de uso

Incluir en `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Generar el CAPTCHA, renderizar las indicaciones interactivas y persistir y validar de forma asíncrona los clics del usuario:

```moonbit
// Modo de función pura sin E/S (adecuado para escenarios en los que el host controla el almacenamiento asíncrono)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// El host escribe de forma asíncrona en el almacenamiento, elimina atómicamente la seed durante la validación y, a continuación, comprueba las coordenadas del clic
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Modo de Store asíncrono (compatible con la suspensión de corrutinas para conectarse a un almacenamiento backend)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Generar el desafío y escribirlo de forma asíncrona en el store (con expiración a nivel de segundos mediante ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips contiene los gráficos de indicación SVG ordenados y ch.rounds[0].webp contiene el flujo de bytes WebP dinámico

// Durante la validación se activa el consumo atómico mediante del(seed) y se revoca la semilla tras verificarla
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Usar funciones independientes para deducir la zona de acierto o generar un único desafío:

```moonbit
// Solo deducir los puntos de validación, sin renderizar la imagen
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Renderizar de forma independiente los gráficos interactivos y el WebP dinámico de una ronda determinada
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Documentación de la interfaz

### Contrato de almacenamiento asíncrono

- `Store`: rasgo de almacenamiento del estado de un desafío único y asíncrono mediante corrutinas, que incluye `async fn put(Self, Bytes, ttl_s~ : Int32)` (escribe la semilla y su tiempo de expiración en segundos) y `async fn del(Self, Bytes) -> Bool` (elimina de forma atómica y devuelve si la semilla era válida)
- `MemStore(max_entries?, now_ms?)`: implementación de referencia de un `Store` mapeado en memoria, compatible con un límite máximo de entradas y una devolución de llamada personalizada para el reloj

### Puntos de entrada para generar y validar

- `Config` / `Config::default()`: configura el ancho y alto del lienzo, la calidad de codificación, el tiempo de expiración, el número de rondas y la tolerancia de acierto
- `create_challenge(cfg, salt, seed)`: función pura sin E/S que genera un `Challenge` con todas las rondas
- `verify_clicks(cfg, salt, seed, clicks)`: función pura sin E/S que valida las coordenadas de los clics y el estado de acierto de los círculos sin realizar asignaciones adicionales
- `Captcha(store, salt, config?)`: vincula el valor de sal `salt` de la implementación, una configuración opcional `Config` y el backend de almacenamiento, y valida los parámetros
- `Captcha::create_with_seed(seed)`: genera de forma asíncrona un `Challenge` y lo escribe en `store` mediante `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: activa una llamada atómica de consumo mediante `del(seed)` y valida las coordenadas de los clics
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: devuelve todos los `Target` (centros y radios de acierto) según un algoritmo de diseño determinista y comprueba si una coordenada se encuentra dentro de alguno
- `generate_round(cfg, salt, seed, round_idx)`: renderiza de forma independiente la imagen de una `Round` y sus indicaciones SVG

### Constantes y errores

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: restricciones para la longitud de la sal, la semilla, el tiempo de expiración predeterminado, el número máximo predeterminado de semillas almacenadas y el número máximo de rondas
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, con un método `message()`

## Diseño de la arquitectura

- Derivación criptográfica determinista: utiliza `hash_uint64_block` de [blake3](https://github.com/anydb-run/api/tree/main/blake3) para derivar semillas sin asignaciones en registros escalares y combina `WyRand` para garantizar la coherencia de las coordenadas de acierto entre los distintos backends
- Fondo de luz ambiental y procesamiento por lotes de partículas: la distribución de partículas precalcula los componentes de fase del seno y el coseno mediante un array de estructuras. El backend Native acelera mediante extensiones C/SIMD el dibujo de la luz ambiental y el aliasing sin ramificaciones de los destellos en ARM64 NEON y x86_64 AVX2; los demás backends ejecutan rutas escalares o SWAR y descartan las zonas no visibles mediante cajas envolventes

## Evaluación del rendimiento

${ ./bench.md }

La configuración del programa de referencia y del análisis de tiempos se encuentra en [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
