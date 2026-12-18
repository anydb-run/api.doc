# hix/captcha

Middleware de captcha par sélection et encapsulation du protocole de ligne pour le serveur RPC `hix`.

Après montage du middleware de routage HTTP, traite automatiquement l'envoi des questions via `POST /captcha` ; lors de l'appel de `extract_captcha` dans la fonction de traitement RPC, décode les coordonnées de clic de l'utilisateur depuis la charge utile étendue des requêtes groupées, invoque la vérification sous-jacente et, en cas d'échec ou d'absence, envoie automatiquement une nouvelle question ainsi qu'une trame d'état `Captcha`.

Le moteur de captcha à particules sous-jacent est décrit dans [captcha](https://github.com/anydb-run/api/tree/main/captcha) ; le stockage sans état des graines basé sur Valkey/Redis se trouve dans [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Exemple d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Monter le middleware de captcha et extraire la vérification sur les points de terminaison RPC protégés :

```moonbit
// Initialiser l'instance de captcha sous-jacente et monter le middleware (écoute par défaut sur POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Appeler l'extracteur à l'intérieur des interfaces RPC nécessitant une vérification homme-machine
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Spécifications des interfaces

### Middleware et extracteur

- `DEFAULT_CAPTCHA_PATH` : chemin de routage par défaut pour la génération de défis, `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES` : taille maximale autorisée en octets pour la charge utile étendue de la réponse de clic
- `CaptchaLayer(cap, path?)` : implémente `@srv.Layer`, intercepte `POST <path>`, renvoie un défi codé en `icode` et définit `Cache-Control: no-store`, tout en injectant le backend de vérification pour les RPC en aval
- `Captcha()` : type de marqueur indiquant que le captcha est validé
- `extract_captcha(ctx)` : décode et vérifie la réponse de clic depuis `ctx.captcha_answer()` (une seule vérification par lot) ; en cas d'absence ou d'échec, génère un nouveau défi et lève une exception `Status(Captcha, ...)` avec une charge utile codée

### Protocole de ligne et aides au codage

- `Seed16(bytes)` / `Seed16::try_new(bytes)` : type d'encapsulation pour une graine de captcha de longueur fixe de 16 octets
- `WireKind` / `WireRound` / `WireChallenge` : structures du protocole de ligne pour les défis, alignées avec `Captcha.hix` côté frontend, prenant en charge `icode_encode()` et `icode_decode(bytes, limit?)`
- `ClickAnswer` : structure de la réponse soumise par le frontend, contenant `seed` et un tableau de coordonnées `clicks`
- `encode_challenge(ch)` : convertit `@captcha.Challenge` en `WireChallenge` et le code en octets
- `decode_click_answer(bytes)` : décode la réponse du client et renvoie `(seed, Array[@captcha.Click])`
