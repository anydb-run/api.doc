# hix/wire

Définition du protocole binaire RPC `hix` et bibliothèque de codage/décodage de trames sans copie.

Définit le format de ligne des requêtes groupées du client `CallLi` (codage `icode`) et des trames de réponse en flux du serveur `Frame`. Intègre le codage/décodage d'entiers non signés de longueur variable LEB128, la correspondance des énumérations d'état et la vérification des limites de traitement par lots.

L'implémentation de l'ordonnancement en temps d'exécution est disponible dans [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Exemples d'utilisation

Importer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Construire une requête groupée, la vérifier puis coder/décoder les trames de réponse :

```moonbit
// Construire un appel groupé incluant des données étendues et vérifier les limites
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// Coder et parcourir en flux les trames de réponse
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Spécifications des interfaces

### Requêtes groupées et extensions

- `CallLi(id_li, func_li, arg_li, extra_li?)` : description des appels groupés transportés dans une seule requête HTTP, avec vérification de la validité des paramètres via `icode_encode()`, `icode_decode(bytes, limit?)` et `check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)` : charge utile étendue attachée à l'ensemble du lot, composée des champs `kind` et `data`.
- `ExtraKind` : énumération des types d'extension, incluant actuellement `CaptchaAnswer` et la méthode de conversion `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER` : constante octet du type d'extension correspondant à la réponse du captcha.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN` : limites par défaut pour le nombre d'appels par lot, la longueur maximale d'un paramètre et la taille maximale du corps de requête.

### Trames de réponse et machine à états

- `Frame(call_id, state, payload)` : structure d'une trame de réponse RPC unique, au format `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)` : encoder en `Bytes` ou écrire par append directement dans `@buf.ByteBuf`.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)` : décoder une trame à partir d'un décalage donné ou extraire la charge utile sans copie, en retournant le décalage de la trame suivante.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)` : décoder toutes les trames de réponse ou les parcourir via un rappel par trame (le parcours s'interrompt prématurément si le rappel retourne `false`).
- `State` : énumération des états des trames, incluant `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`. Fournit `to_byte()`, `from_byte(b)` et `is_terminal()`.
- `FrameError` : type d'erreur de décodage de trame, incluant `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` et `message()`.
