# captcha

Bibliothèque de génération et de vérification de CAPTCHA à particules lumineuses, prenant en charge les cibles Native, Wasm, Wasm-GC et JS.

L'image de défi est rendue sous forme d'animation WebP dynamique. Elle s'appuie en interne sur [webp](https://github.com/anydb-run/api/tree/main/webp) pour l'encodage d'animation avec perte, et utilise [blake3](https://github.com/anydb-run/api/tree/main/blake3) pour la dérivation déterministe de clés et le flux pseudo-aléatoire WyRand, garantissant une cohérence coordonnée par coordonnée entre les zones de correspondance sans état et l'implémentation Rust.

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/captcha",
}
```

Générer le CAPTCHA, rendre les indications interactives, puis persister et vérifier de manière asynchrone les clics de l'utilisateur :

```moonbit
// Mode fonction pure sans E/S (adapté lorsque l'hôte gère lui-même le stockage asynchrone)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// L'hôte écrit de manière asynchrone dans le stockage, supprime atomiquement seed lors de la vérification, puis compare les coordonnées des clics
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Mode Store asynchrone (prend en charge la suspension de coroutine pour l'intégration à un stockage backend)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Générer le défi et l'écrire de manière asynchrone dans le store (avec un délai d'expiration en secondes ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips contient les graphiques d'indication SVG ordonnés ; ch.rounds[0].webp est le flux d'octets WebP dynamique

// La vérification déclenche une consommation atomique del(seed) et révoque la graine après validation
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Déduire les zones de correspondance ou générer un défi d'une ronde à l'aide de fonctions indépendantes :

```moonbit
// Seule la déduction des points de vérification est effectuée, sans rendu d'image
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Rendu indépendant des graphiques interactifs et du WebP dynamique pour une ronde spécifiée
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Spécifications des interfaces

### Contrat de stockage asynchrone

- `Store` : trait de stockage asynchrone de coroutines pour l'état de défi à usage unique, comprenant `async fn put(Self, Bytes, ttl_s~ : Int32)` (écriture de la graine et du délai d'expiration en secondes) et `async fn del(Self, Bytes) -> Bool` (suppression atomique avec retour indiquant si la graine était valide)
- `MemStore(max_entries?, now_ms?)` : implémentation de référence d'un `Store` en mémoire, prenant en charge une limite maximale d'entrées et un rappel d'horloge personnalisé

### Points d'entrée de génération et de vérification

- `Config` / `Config::default()` : configuration de la largeur et de la hauteur du canevas, de la qualité d'encodage, du délai d'expiration, du nombre de rondes et de la tolérance de correspondance
- `create_challenge(cfg, salt, seed)` : fonction pure sans E/S, générant un `Challenge` contenant toutes les rondes
- `verify_clicks(cfg, salt, seed, clicks)` : fonction pure sans E/S, vérifiant les coordonnées des clics et l'état de correspondance avec les zones circulaires, sans allocation supplémentaire
- `Captcha(store, salt, config?)` : lie le sel de déploiement `salt`, une configuration optionnelle `Config` et un backend de stockage, puis valide les paramètres
- `Captcha::create_with_seed(seed)` : génère de manière asynchrone un `Challenge` et l'écrit dans `store` via `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)` : déclenche un appel atomique de consommation `del(seed)` et vérifie les coordonnées des clics
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)` : renvoie tous les `Target` (centres et rayons de correspondance) selon un algorithme de disposition déterministe et détermine si une coordonnée correspond à l'un d'eux
- `generate_round(cfg, salt, seed, round_idx)` : rend indépendamment l'image d'une ronde `Round` ainsi que les indications SVG

### Constantes et erreurs

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND` : contraintes relatives au sel, à la graine, au délai d'expiration par défaut, au nombre maximal de graines mises en cache par défaut et au nombre maximal de rondes
- `CaptchaError` : `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, avec une méthode `message()`

## Conception architecturale

- Dérivation cryptographique déterministe : utilisation de `hash_uint64_block` de [blake3](https://github.com/anydb-run/api/tree/main/blake3) pour dériver des graines sans allocation dans des registres scalaires, combiné à `WyRand` afin d'assurer la cohérence des coordonnées de correspondance entre les backends
- Fond lumineux et traitement par lots des particules : la distribution des particules utilise des tableaux de structures pour précalculer les composantes de phase sinusoïdale et cosinusoïdale ; le backend Native accélère, via des extensions C/SIMD, le rendu de la lumière ambiante et le masquage sans branchement des taches lumineuses sur ARM64 NEON et x86_64 AVX2, tandis que les autres backends exécutent des chemins scalaires ou SWAR et éliminent les zones invisibles à l'aide de boîtes englobantes

## Évaluation des performances

${ ./bench.md }

La configuration du programme de référence et de l'analyse des temps d'exécution est disponible dans [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
